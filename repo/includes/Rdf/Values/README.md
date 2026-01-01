# Wikibase Value Node Hashing

Overview of how MediaWiki Wikibase generates hashes for value nodes (`wdv:`) based on source code analysis from `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/`.

## Architecture

```
ValueSnakRdfBuilder (interface)
         ↓
         ↓
ComplexValueRdfHelper
         ↓
    ValueSnak::getHash()
         ↓
   HashDedupeBag
         ↓
  Value node URI (wdv:xxx)
```

## Key Components

### 1. ValueSnakRdfBuilder (Interface)
**File:** `mediawiki-extensions-Wikibase/repo/includes/Rdf/ValueSnakRdfBuilder.php`

Interface for mapping Wikibase values to RDF.

**Key Method:**
```php
addValue(
    RdfWriter $writer,
    string $propertyValueNamespace,  // e.g., http://www.wikidata.org/prop/statement/value/
    string $propertyValueLName,      // e.g., psv
    string $dataType,             // e.g., wikibase-item
    string $snakNamespace,         // e.g., http://www.wikidata.org/prop/statement/
    PropertyValueSnak $snak
)
```

### 2. ComplexValueRdfHelper
**File:** `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/ComplexValueRdfHelper.php`

Helper class that creates value nodes for complex values (time, quantity, globe-coordinate).

**Key Method:**
```php
attachValueNode(
    RdfWriter $writer,
    string $propertyValueNamespace,
    string $propertyValueLName,
    string $dataType,
    string $snakNamespace,
    DataValue $value
)
```

**Process:**
1. Calls `$value->getHash()` to generate value node URI
2. Checks if value node already exists via `$dedupeBag->alreadySeen()`
3. If not seen, creates value node using `$valueNodeWriter`
4. Returns value node LName or `null`

### 3. HashDedupeBag
**File:** `mediawiki-extensions-Wikibase/repo/includes/Rdf/HashDedupeBag.php`

Hash-based deduplication cache for value nodes.

**Purpose:** Prevents duplicate value nodes while handling hash collisions.

**Algorithm:**
```php
// Key format: namespace + hash (truncated to cutoff characters)
$key = $namespace . substr($hash, 0, $cutoff);

// Check if value seen before
if ($this->bag[$key] === $hash) {
    return true;  // Already exists
}

// New value - store it
$this->bag[$key] = $hash;
return false;
```

**Parameters:**
- `$cutoff` - Number of hash characters to use (default: 5)
  - With MD5 hex: `16^5 = 1,048,576` max bag size
  - Larger cutoff = fewer collisions, larger bag

### 4. GlobeCoordinateRdfBuilder
**File:** `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/GlobeCoordinateRdfBuilder.php`

Specialized RDF builder for globe coordinate values.

**Key Features:**
- Extends `ValueSnakRdfBuilder`
- Uses `$complexValueHelper` for value node creation
- Formats WKT (Well-Known Text) literals: `Point(longitude latitude)`
- Handles precision normalization

**WKT Format Example:**
```turtle
# Globe coordinate literal (direct claim)
wdt:P625 "Point(1.88108 50.94636)"^^geo:wktLiteral .

# Globe coordinate value node (statement value)
psv:P625 wdv:abc123...
wdv:abc123 a wikibase:GlobecoordinateValue ;
    wikibase:geoLatitude "50.94636"^^xsd:double ;
    wikibase:geoLongitude "1.88108"^^xsd:double ;
    wikibase:geoPrecision "1.0E-5"^^xsd:double ;
    wikibase:geoGlobe <http://www.wikidata.org/entity/Q2> .
```

## Hash Generation Process

### For Globe Coordinates

Based on `GlobeCoordinateValue::getHash()` (in data model):

**Input:**
- Latitude: `50.94636`
- Longitude: `1.88108`
- Precision: `1e-05` (scientific notation)
- Globe: `http://www.wikidata.org/entity/Q2`

**Serialized string (for hashing):**
```
P625:g:50.94636:1.88108:1.0E-5:http://www.wikidata.org/entity/Q2
```

**MD5 hash result:** `cbdd5cd9651146ec5ff24078a3b84fb4`

### For Time Values

Based on `TimeValue::getHash()`:

**Input:**
- Time: `"+2018-09-05T00:00:00Z"`
- Timezone: `0`
- Precision: `11`
- Calendar model: `http://www.wikidata.org/entity/Q1985727`

**Note:** Leading `+` is **not** removed for timezone 0 in hash input.

**Serialized string (for hashing):**
```
P5017:t:+2018-09-05T00:00:00Z:0:11:http://www.wikidata.org/entity/Q1985727
```

## Value Node URI Format

Value node URIs are generated as MD5 hashes:

```
wdv:{32-character-hexadecimal-hash}
```

**Example:**
- `wdv:cbdd5cd9651146ec5ff24078a3b84fb4` - Globe coordinate node
- `wdv:c972163adcfbcee7eecdc4633d8ba455` - Time value node

## Deduplication Strategy

**Problem:** Identical values should map to same value node URI to reduce RDF size.

**Solution:** HashDedupeBag tracks which values have been written as value nodes.

**Cache Key Format:**
```
{namespace}:{truncated-hash}
```

Where:
- `namespace` - Property namespace (e.g., `http://www.wikidata.org/prop/statement/value/`)
- `truncated-hash` - First N characters of hash (controlled by `$cutoff`)

**Collision Handling:**
When hash collision occurs (two different values produce same truncated hash):
1. Old value is "evicted" from cache
2. New value replaces it
3. Both values get written (some data duplication possible)

This is acceptable trade-off for memory efficiency vs. perfect deduplication.

## Precision Formatting

**Scientific Notation Normalization:**

Wikibase normalizes precision values to remove leading zeros in exponents:

**Before:** `1.0E-05` (Python default)
**After:** `1.0E-5` (Wikidata format)

**Implemented in:** `ComplexValueRdfHelper::attachValueNode()` via precision formatting

**Example:**
```php
$precision = $value->getPrecision();  // e.g., 1e-05

if ($precision === null) {
    // No precision specified - use default 1/3600
    $precision = 1 / 3600;
}

// Write to RDF
$valueWriter->say('geoPrecision', $precision, 'xsd', 'double');
```

## Files Reference

**Core Classes:**
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/ComplexValueRdfHelper.php`
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/HashDedupeBag.php`
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/ValueSnakRdfBuilder.php`

**Specific Value Builders:**
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/GlobeCoordinateRdfBuilder.php`
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/TimeRdfBuilder.php`
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/QuantityRdfBuilder.php`
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/Values/EntityIdRdfBuilder.php`

**Hash Utilities:**
- `mediawiki-extensions-Wikibase/repo/includes/Rdf/HashDedupeBag.php`
- `mediawiki-extensions-Wikibase/lib/packages/wikibase/data-model/src/Internal/MapValueHasher.php`

## Key Insights for Implementation

1. **Hash consistency is critical** - Same serialization must produce same hash across all contexts
2. **Precision must be formatted identically** - Scientific notation normalization required
3. **Namespace separation** - Different value types may have same hash but different namespaces
4. **Deduplication is cache-based** - Not perfect, but efficient and acceptable
5. **Time value format** - Leading `+` is part of hash input, but may be removed in output
