# Feet-Inches, Room Area & Flooring Box Waste Math

Clean helper formulas for remodeling material estimates without rounding drift.

## 1. Exact Feet + Inches + Fraction to Decimal Feet

```python
from math import ceil

def to_decimal_feet(feet: int, inches: float = 0.0) -> float:
    return feet + inches / 12.0

def flooring_boxes_needed(area_sqft: float, sqft_per_box: float, waste_pct: float = 10.0) -> int:
    gross = area_sqft * (1.0 + waste_pct / 100.0)
    return ceil(gross / sqft_per_box)

def linear_feet_from_sqft(area_sqft: float, board_face_width_inches: float) -> float:
    return area_sqft / (board_face_width_inches / 12.0)
```

## 2. Typical Waste Percentages
- **10%** — standard rectangular rooms with straight lay
- **15%** — diagonal, herringbone, or rooms with closets / angled walls

## Interactive Multi-Room Browser Calculator

To run multi-room area totals, flooring box counts, feet-and-inches arithmetic, and linear-foot conversions directly in your browser, use **[Square Footage Calculator](https://squarefootagecalculator.co/)**.
