# MediaWiki Wikibase RDF Builder Architecture

Complete reference for the RDF builder system in `mediawiki-extensions-Wikibase/repo/includes/Rdf/`.

## Directory Structure

```
Rdf/
├── Core Components
│   ├── RdfBuilderFactory.php           # Main factory for creating RdfBuilder instances
│   ├── RdfBuilder.php               # Main RDF generation orchestrator
│   ├── RdfProducer.php               # Interface defining RDF production options (flags)
│   └── RdfVocabulary.php            # Central vocabulary/namespace definitions
│
├── Entity Builders
│   ├── EntityRdfBuilder.php           # Base interface for entity RDF generation
│   ├── EntityStubRdfBuilder.php       # Minimal entity stub generation
│   ├── ItemRdfBuilder.php            # Item-specific RDF builder
│   └── PropertyRdfBuilder.php         # Property-specific RDF builder
│
├── Statement Builders
│   ├── SnakRdfBuilder.php             # Base interface for value/snak RDF building
│   ├── ValueSnakRdfBuilder.php         # Interface for value-specific RDF building
│   ├── DispatchingValueSnakRdfBuilder.php  # Dispatcher to appropriate value builder
│   ├── FullStatementRdfBuilder.php    # Full statement generation (with qualifiers/references)
│   ├── TruthyStatementRdfBuilder.php  # Truthy statement generation (best rank only)
│   └── FullStatementRdfBuilderFactory.php
│
├── Helper Classes
│   ├── ComplexValueRdfHelper.php     # Complex value node creation (time, quantity, globe)
│   ├── HashDedupeBag.php             # MD5-based value deduplication cache
│   ├── DedupeBag.php                 # Interface for deduplication strategies
│   ├── NullDedupeBag.php             # No-op deduplication implementation
│   ├── DateTimeValueCleaner.php        # Time value normalization/cleaning
│   ├── JulianDateTimeValueCleaner.php   # Julian calendar handling
│   ├── EntityMentionListener.php        # Tracks entity references during RDF generation
│   ├── NullEntityMentionListener.php   # No-op entity mention tracking
│   └── UnknownFlavorException.php     # Exception for unsupported RDF flavors
│
├── Specialized Builders
│   ├── TermsRdfBuilder.php           # Labels, descriptions, aliases
│   ├── SiteLinksRdfBuilder.php        # Wikipedia/other site links
│   └── PropertySpecificComponentsRdfBuilder.php  # Property metadata (p:, ps:, psv:, etc.)
│
├── Factory Classes
│   ├── EntityRdfBuilderFactory.php
│   ├── EntityStubRdfBuilderFactory.php
│   ├── FullStatementRdfBuilderFactory.php
│   ├── TruthyStatementRdfBuilderFactory.php
│   └── ValueSnakRdfBuilderFactory.php
│
└── Values/                         # Specific value type builders (see Values/README.md)
    ├── GlobeCoordinateRdfBuilder.php
    ├── TimeRdfBuilder.php
    ├── QuantityRdfBuilder.php
    └── ...
```

## Core Architecture Flow

```
EntityDocument (JSON)
         ↓
    RdfBuilderFactory::getRdfBuilder()
         ↓
    RdfBuilder
         ↓
    ┌──────────┬──────────┬──────────┐
    ↓          ↓          ↓          ↓
ItemRdf   Terms   Truthy   FullStatement
Builder     Builder   Statement  Builder
    ↓          ↓          ↓          ↓
[Metadata] [Labels/   [Direct    [All Statements
            Descriptions]   Claims (wdt:)]
    ↓
  Wikidata Turtle RDF
```

## 1. RdfVocabulary.php

**Purpose:** Central repository for all RDF namespaces, vocabulary terms, and URI mappings.

**Key Constants:**

### Format Versions
```php
public const FORMAT_VERSION = '1.0.0';
public const ONTOLOGY_VERSION = '1.0';
public const ONTOLOGY_URI = 'http://wikiba.se/ontology#1.0';
```

### Node Namespaces
| Prefix | URI                                    | Usage               |
|--------|----------------------------------------|---------------------|
| `wd`    | http://www.wikidata.org/entity/       | Entity URIs         |
| `wds`   | http://www.wikidata.org/entity/statement/ | Statement nodes      |
| `wdref` | http://www.wikidata.org/reference/    | Reference nodes      |
| `wdv`   | http://www.wikidata.org/value/         | Value nodes          |
| `wdata` | https://www.wikidata.org/wiki/Special:EntityData/ | Data nodes          |

### Predicate Namespaces
| Prefix | URI                                          | Example            |
|--------|----------------------------------------------|--------------------|
| `wdt`   | http://www.wikidata.org/prop/direct/     | wdt:P31            |
| `p`     | http://www.wikidata.org/prop/            | p:P31               |
| `ps`    | http://www.wikidata.org/prop/statement/     | ps:P31              |
| `psv`   | http://www.wikidata.org/prop/statement/value/ | psv:P31            |
| `psn`   | http://www.wikidata.org/prop/statement/value-normalized/ | psn:P31         |
| `pq`     | http://www.wikidata.org/prop/qualifier/    | pq:P577            |
| `pqv`   | http://www.wikidata.org/prop/qualifier/value/ | pqv:P577           |
| `pqn`   | http://www.wikidata.org/prop/qualifier/value-normalized/ | pqn:P577    |
| `pr`     | http://www.wikidata.org/prop/reference/    | pr:P248             |
| `prv`   | http://www.wikidata.org/prop/reference/value/ | prv:P248           |
| `prn`   | http://www.wikidata.org/prop/reference/value-normalized/ | prn:P248    |
| `wdtn`  | http://www.wikidata.org/prop/direct-normalized/ | wdtn:P31          |
| `wdno`  | http://www.wikidata.org/prop/novalue/     | wdno:P31           |

**Example Usage:**
```php
// Get namespace URI
$uri = $vocabulary->getNamespaceURI('ps');  // http://www.wikidata.org/prop/statement/

// Get entity local name
$lname = $vocabulary->getEntityLName($entityId);  // Q42

// Get statement local name
$lname = $vocabulary->getStatementLName($statement);  // Q42-XXX-YYY-ZZZ
```

### Value Type Mapping
```php
$vocabulary->getEntityTypeName('item');     // wikibase:Item
$vocabulary->getEntityTypeName('property'); // wikibase:Property
$vocabulary->getValueTypeName($value);   // wikibase:TimeValue, etc.
```

## 2. RdfBuilder.php

**Purpose:** Main orchestrator for RDF generation using the Builder pattern.

**Key Responsibilities:**
- Coordinate multiple specialized builders (terms, statements, site links)
- Manage flavor flags (truthy vs. full statements)
- Track entity mentions for `wdno:` no-value references
- Handle different entity types (items, properties, lexemes)

**Flavor Flags (from `RdfProducer`):**

| Flag                    | Binary | Description                                    |
|-------------------------|--------|------------------------------------------------|
| `PRODUCE_TRUTHY`      | 0x0001 | Generate truthy statements (best rank only)        |
| `PRODUCE_ALL`         | 0x0002 | Generate all statements (with qualifiers/references)      |
| `PRODUCE_QUALIFIERS`  | 0x0004 | Include qualifiers in output                          |
| `PRODUCE_REFERENCES`   | 0x0008 | Include references in output                           |
| `PRODUCE_SITELINKS`    | 0x0010 | Include Wikipedia/sitelink data                         |
| `PRODUCE_PROPERTIES`   | 0x0020 | Generate property ontology definitions                    |
| `PRODUCE_FULL_VALUES`  | 0x0040 | Generate full value nodes (psv:/pqv:/prv:)           |
| `PRODUCE_VERSION_INFO` | 0x0080 | Include format version header                          |
| `PRODUCE_RESOLVED`     | 0x0100 | Generate metadata for all referenced entities               |
| `PRODUCE_NORMALIZED`  | 0x0200 | Include normalized values                             |
| `PRODUCE_PAGE_PROPS`    | 0x0400 | Include page metadata (statement counts, etc.)          |
| `PRODUCE_ALL`          | 0xFFFF | Enable all options                                   |

**Typical Usage:**
```php
$flavor = RdfProducer::PRODUCE_ALL | RdfProducer::PRODUCE_SITELINKS;

$builder = new RdfBuilder(
    $vocabulary,
    $entityRdfBuilderFactory,
    $flavor,
    $rdfWriter,
    $dedupeBag,
    $entityContentFactory,
    $entityStubRdfBuilderFactory,
    $entityRevisionLookup
);

$builder->addEntity($entityDocument);
```

## 3. ItemRdfBuilder.php

**Purpose:** Main builder for Wikibase items (Q123 entities).

**Composition:**
```php
class ItemRdfBuilder implements EntityRdfBuilder {
    private ?SiteLinksRdfBuilder $siteLinksRdfBuilder;
    private ?TruthyStatementRdfBuilder $truthyStatementRdfBuilder;
    private TermsRdfBuilder $termsRdfBuilder;
    private ?FullStatementRdfBuilder $fullStatementRdfBuilder;
}
```

**Flavor Handling:**
```php
public function __construct(int $flavorFlags, ...) {
    // Truthy statements (direct claims: wdt:Q42 → Q5)
    if ($flavorFlags & RdfProducer::PRODUCE_TRUTHY_STATEMENTS) {
        $this->truthyStatementRdfBuilder = ...;
    }

    // Full statements (with qualifiers/references: p:P31 → wds:Q42-ABC)
    if ($flavorFlags & RdfProducer::PRODUCE_ALL_STATEMENTS) {
        $this->fullStatementRdfBuilder = ...;
    }
}
```

**Entity Mention Tracking:**
- Tracks all QIDs referenced in statements/qualifiers/references
- Used to generate `wdno:P31` no-value constraints
- Prevents missing entity errors

## 4. TermsRdfBuilder.php

**Purpose:** Generate entity metadata (labels, descriptions, aliases).

**Label Predicates:**
```php
[
    ['rdfs', 'label'],         // rdfs:label "Douglas Adams"@en
    ['skos', 'prefLabel'],     // skos:prefLabel "Douglas Adams"@en
    ['schema', 'name'],         // schema:name "Douglas Adams"@en
]
```

**Description Predicate:**
```php
['schema', 'description']  // schema:description "English author..."@en
```

**Alias Predicates:**
```php
[
    ['rdfs', 'label'],         // rdfs:label "Doug Adams"@en
    ['skos', 'altLabel'],     // skos:altLabel "Douglas Noel Adams"@en
]
```

## 5. TruthyStatementRdfBuilder vs FullStatementRdfBuilder

### TruthyStatementRdfBuilder

**Output:** Direct assertions without qualifiers/references
```turtle
wd:Q42 wdt:P31 wd:Q5 .
wd:Q42 wdt:P27 wd:Q21 .
```

**Use Cases:**
- Query service optimization
- Simple indexing
- Truthy RDF dumps

### FullStatementRdfBuilder

**Output:** Full statement nodes with qualifiers/references
```turtle
wd:Q42 p:P31 wds:Q42-ABC-DEF-123 .
wds:Q42-ABC-DEF-123 a wikibase:Statement, wikibase:BestRank ;
    ps:P31 wd:Q5 ;
    wikibase:rank wikibase:NormalRank ;
    pq:P577 "1952-03-11"^^xsd:dateTime ;
    prov:wasDerivedFrom wdref:XYZ-ABC .
```

**Use Cases:**
- Full RDF dumps
- Statement analysis
- Reproducible exports

## 6. SiteLinksRdfBuilder.php

**Purpose:** Generate Wikipedia/other sitelink connections.

**Output Format:**
```turtle
<https://en.wikipedia.org/wiki/Douglas_Adams> a schema:Article ;
    schema:about wd:Q42 ;
    schema:inLanguage "en" ;
    schema:isPartOf <https://en.wikipedia.org/> ;
    schema:name "Douglas Adams"@en .
```

**Schema.org Integration:**
- `schema:Article` - Type for page/article
- `schema:about` - Links to Wikidata entity
- `schema:inLanguage` - Page language
- `schema:isPartOf` - Site/part of site
- `schema:name` - Page title in specific language

## 7. DispatchingValueSnakRdfBuilder.php

**Purpose:** Route value RDF building to appropriate specialized builder.

**Builder Lookup:**
```php
private function getValueBuilder(
    ?string $dataTypeId,      // e.g., "wikibase-item"
    string $dataValueType,   // e.g., "time"
    string $propertyValueNamespace,
    string $propertyValueLName,
    PropertyValueSnak $snak
): ?ValueSnakRdfBuilder {
    // Priority 1: Property data type (P31, P123, etc.)
    if ($dataTypeId !== null) {
        if (isset($this->valueBuilders["PT:$dataTypeId"])) {
            return $this->valueBuilders["PT:$dataTypeId"];
        }
    }

    // Priority 2: Value type (TimeValue, GlobeCoordinateValue, etc.)
    if (isset($this->valueBuilders["VT:$dataValueType"])) {
        return $this->valueBuilders["VT:$dataValueType"];
    }
}
```

**Fallback:**
```php
if (!$builder) {
    // Emit a comment to prevent invalid RDF state
    $writer->say('rdfs', 'comment')->text(
        "broken $propertyValueNamespace:$propertyValueLName triple, please ignore",
        'en'
    );
}
```

## 8. Helper Classes

### ComplexValueRdfHelper

**Location:** `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/ComplexValueRdfHelper.php`

**Purpose:** Create value nodes for complex value types (time, quantity, globe-coordinate).

**Key Method:**
```php
public function attachValueNode(
    RdfWriter $writer,
    string $propertyValueNamespace,
    string $propertyValueLName,
    string $dataType,
    string $snakNamespace,
    DataValue $value,
    bool $normalized = false
): ?string
```

**Flow:**
1. Get hash: `$value->getHash()`
2. Check deduplication: `$dedupeBag->alreadySeen($hash, 'V')`
3. If not seen, create value node
4. Return value node local name (or null if duplicate)

### HashDedupeBag

**Location:** `mediawiki-extensions-Wikibase/repo/includes/Rdf/HashDedupeBag.php`

**Purpose:** MD5-based deduplication cache for value nodes.

**Algorithm:**
```php
public function alreadySeen(string $hash, string $namespace = ''): bool {
    // Truncate hash to N characters (default: 5 for MD5 hex)
    $key = $namespace . substr($hash, 0, $this->cutoff);

    // Check cache
    if (array_key_exists($key, $this->bag) &&
        $this->bag[$key] === $hash) {
        return true;  // Value already exists
    }

    // New value - store it
    $this->bag[$key] = $hash;
    return false;
}
```

**Trade-offs:**
- Cutoff 5 → max 16^5 = 1,048,576 bag entries
- Smaller cutoff = more collisions, smaller bag
- Larger cutoff = fewer collisions, larger bag
- Collision = evict old value, write both (acceptable)

### DateTimeValueCleaner & JulianDateTimeValueCleaner

**Purpose:** Clean and normalize time values for RDF output.

**Responsibilities:**
- Handle Julian calendar dates
- Clean timezone information
- Ensure proper ISO 8601 formatting

## 9. PropertySpecificComponentsRdfBuilder.php

**Purpose:** Generate property ontology definitions (p:, ps:, psv:, etc.).

**Output Example:**
```turtle
wd:P31 a wikibase:Property ;
    rdfs:label "instance of"@en ;
    wikibase:propertyType <http://wikiba.se/ontology#WikibaseItem> ;
    wikibase:directClaim wdt:P31 ;
    wikibase:claim p:P31 ;
    wikibase:statementProperty ps:P31 ;
    wikibase:statementValue psv:P31 ;
    wikibase:qualifier pq:P31 ;
    wikibase:qualifierValue pqv:P31 ;
    wikibase:reference pr:P31 ;
    wikibase:referenceValue prv:P31 ;
    wikibase:novalue wdno:P31 .
```

**Key Features:**
- Property type declarations (owl:ObjectProperty, owl:DatatypeProperty)
- Vocabulary links (wikibase:directClaim, etc.)
- No-value class generation (wdno:P31 with owl:complementOf restriction)

## 10. EntityMentionListener

**Purpose:** Track all QIDs referenced during RDF generation.

**Interface:**
```php
interface EntityMentionListener {
    public function mentionEntity(string $entityId);
    public function getMentionedEntities(): array;
}
```

**Use Cases:**
1. Generate no-value constraints: `wdno:P31 a owl:Class ; owl:complementOf _:abc123`
2. Prefetch entity stubs for referenced entities
3. Validate entity completeness

**Null Implementation:**
```php
class NullEntityMentionListener implements EntityMentionListener {
    public function mentionEntity(string $entityId): void {
        // No-op
    }

    public function getMentionedEntities(): array {
        return [];
    }
}
```

## Complete RDF Generation Flow

```
1. Create RdfBuilderFactory
         ↓
2. Get RdfBuilder (with flavor flags)
         ↓
3. Add EntityDocument
         ↓
    ├─→ TermsRdfBuilder: Add labels, descriptions, aliases
    │         ↓
    │  rdfs:label "Douglas Adams"@en
    │  schema:description "English writer..."@en
    │  skos:altLabel "Doug"@en
    │
    ├─→ TruthyStatementRdfBuilder: Add direct claims (wdt:)
    │         ↓
    │  wd:Q42 wdt:P31 wd:Q5
    │  wd:Q42 wdt:P27 wd:Q21
    │
    ├─→ FullStatementRdfBuilder: Add statement nodes (p:)
    │         ↓
    │  wd:Q42 p:P31 wds:Q42-ABC-DEF
    │  wds:Q42-ABC-DEF a wikibase:Statement
    │      ps:P31 wd:Q5
    │      pq:P577 "1952-03-11"^^xsd:dateTime
    │      prov:wasDerivedFrom wdref:XYZ
    │
    ├─→ SiteLinksRdfBuilder: Add sitelinks
    │         ↓
    │  <https://en.wikipedia.org/wiki/...> schema:about wd:Q42
    │
    ├─→ EntityMentionListener: Track referenced QIDs
    │         ↓
    │  [Q5, Q21, Q328, ...]
    │
    └─→ PropertySpecificComponents: Generate property ontology
              ↓
              wd:P31 a wikibase:Property
              p:P31 a owl:ObjectProperty
              ps:P31 a owl:ObjectProperty
              psv:P31 a owl:ObjectProperty
              wdno:P31 a owl:Class
```

## Key Design Patterns

### Builder Pattern
- Multiple specialized builders for different entity/value types
- Dispatching builder selects appropriate implementation
- Easy to extend with new value types

### Factory Pattern
- RdfBuilderFactory creates configured RdfBuilder
- Separate factories for different builder types
- Flavor flags control which builders are instantiated

### Strategy Pattern
- Different deduplication strategies (HashDedupeBag, NullDedupeBag)
- Pluggable value builders via registration
- Flexible flavor handling via bitwise flags

### Visitor Pattern
- EntityRdfBuilder "visits" EntityDocument
- Delegates to specialized components
- Each component extracts specific data

## Integration Points for Extensions

### Custom Value Types

To add support for a new value type:

1. Implement `ValueSnakRdfBuilder` interface
2. Register with `DispatchingValueSnakRdfBuilder`
3. Implement `getHash()` method on data value class
4. Add data type to `RdfVocabulary` for type mapping

### Custom Entity Types

To add support for new entity type (lexeme, sense, etc.):

1. Implement `EntityRdfBuilder` interface
2. Add type mapping to `RdfVocabulary::getEntityTypeName()`
3. Register in `RdfBuilderFactory` or create factory

### Custom Deduplication

To implement different deduplication strategy:

1. Implement `DedupeBag` interface
2. Pass to `RdfBuilder` constructor
3. Use in `ComplexValueRdfHelper` for value nodes

## References

- **Values Directory:** `Values/README.md` - Detailed value node generation
- **Globe Coordinate:** `Values/GlobeCoordinateRdfBuilder.php` - WKT formatting
- **Time:** `Values/TimeRdfBuilder.php` - ISO 8601 handling
- **Quantity:** `Values/QuantityRdfBuilder.php` - Unit normalization
- **Hashing:** `HashDedupeBag.php` - MD5 deduplication algorithm
- **Vocabulary:** `RdfVocabulary.php` - Namespace definitions
