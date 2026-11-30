# Methods and records

| Method | Common use |
|---|---|
| Unit conversion | Convert between supported units, including temperature intervals. |
| Inventory reorder point | Combine lead-time demand and safety stock with the selected rounding policy. |
| Material yield | Calculate yield from input and output quantities. |
| Overall equipment effectiveness | Evaluate availability, performance, and quality given the supplied production components. |
| Simple return on investment | Compare net gain with investment using a declared basis. |
| Constant-savings payback | Calculate payback from constant annual net savings. |

A request includes the schema version, method ID, method version, and inputs. A record adds the result, status, diagnostics, and provenance. Fractions carry exact numerator and denominator values. Decimal display values are intended for reading.

Use `methods` to read the supported input contracts. When replay reports a mismatch, compare the saved record with the original export and check that you’re using a compatible method version. A verified record establishes reproducibility from those inputs.

[Back to the wiki home](Home)
