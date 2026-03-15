# Data Model Mapping: Excel → Power BI → DAX

## Table Structure Analysis

### **Metric Table** (Core calculation parameters)
```yaml
excel_columns:
  - ut_min: Minimum acceptable value (maps to Calculations.pdf Min)
  - ut_max: Maximum target value (maps to Calculations.pdf Max) 
  - ut_target: Target value (maps to Calculations.pdf Target)
  - ut_isdecreasing: Boolean for inverse metrics (lower = better)
  - ut_isincreasing: Boolean for standard metrics (higher = better)
  - ut_isannual: Annual frequency flag
  - ut_ismonthly: Monthly frequency flag
  - ut_isaverage: Use average for YTD calculation
  - ut_issum: Use sum for YTD calculation
  - ut_isfixed: Single value input
  - ut_inputunitofmeasure: Input unit type
  - ut_outputunitofmeasure: Output unit type

powerbi_mapping:
  - Min → YTD Min calculation
  - Max → YTD Max calculation  
  - Target → YTD Target calculation
  - IsDecreasing/IsIncreasing → Measure Type logic
  - IsAnnual/IsMonthly → Frequency handling
  - IsAverage/IsSum → YTD aggregation method
```

### **Metric Link Table** (Points allocation)
```yaml
excel_columns:
  - ut_point: Total Potential Points for this metric
  - ut_metric: FK to Metric table
  - ut_priority: FK to Priority table
  - ut_scorecard: FK to Scorecard table

powerbi_mapping:
  - ut_point → Total Potential Points in scoring calculations
  - Links enable metric-level point allocation validation
```

### **Metri Entry Table** (Actual performance data)
```yaml
excel_columns:
  - ut_numerator: Value input (or numerator for non-fixed)
  - ut_denomirator: Denominator for non-fixed calculations
  - ut_fiscalmonth: FK to Month table for YTD calculations
  - ut_metric: FK to Metric table

powerbi_mapping:
  - ut_numerator/ut_denomirator → YTD Value calculation
  - ut_fiscalmonth → Time intelligence for YTD aggregation
```

## Business Logic Implementation Map

### **6-Band Scoring Logic** (From Calculations.pdf)
```yaml
increasing_measures:
  dark_red_zero: "YTD Value < (ut_min * 0.5) → 0 points"
  dark_red: "YTD Value 50%-80% ut_min → Base: ut_point*0.2 + Additional"
  light_red: "YTD Value 80%-100% ut_min → Base: ut_point*0.4 + Additional" 
  yellow: "YTD Value ut_min-ut_target → Base: ut_point*0.6 + Additional"
  light_green: "YTD Value ut_target-ut_max → Base: ut_point*0.8 + Additional"
  dark_green: "YTD Value ≥ ut_max → ut_point (full points)"

decreasing_measures:
  dark_green: "YTD Value ≤ ut_max → ut_point (full points)"
  light_green: "YTD Value ut_max-ut_target → Base: ut_point*0.8 + Additional"
  yellow: "YTD Value ut_target-ut_min → Base: ut_point*0.6 + Additional"
  light_red: "YTD Value ut_min-120%*ut_min → Base: ut_point*0.4 + Additional"
  dark_red: "YTD Value 120%-150%*ut_min → Base: ut_point*0.2 + Additional"
  dark_red_zero: "YTD Value > (ut_min * 1.5) → 0 points"
```

### **YTD Calculation Logic**
```yaml
monthly_metrics:
  sum_method: "SUM(ut_numerator) / SUM(ut_denomirator) when ut_issum=True"
  average_method: "AVERAGE(ut_numerator / ut_denomirator) when ut_isaverage=True"
  
annual_metrics:
  single_value: "Use single entry value, ignore YTD aggregation"
  timing_rule: "Only allow entry in FM12 for standard users"
```

### **Unit Conversion Requirements**
```yaml
input_output_conversion:
  decimal_to_percent: "Multiply by 100 when input=decimal, output=percent"
  percent_to_percent: "No conversion when input=percent, output=percent"
  currency_formatting: "Apply $ and 2 decimal places for currency output"
  integer_rounding: "Remove decimals for integer output"
```

## DAX Measure Architecture

### **Core Measures Needed**
1. **YTD Value**: Aggregate ut_numerator/ut_denomirator based on frequency and calculation type
2. **YTD Min/Target/Max**: Calculate YTD thresholds based on fiscal month
3. **Measure Type**: Determine Increasing vs Decreasing logic
4. **Performance Band**: Identify which of 6 bands the YTD Value falls into
5. **Base Points**: Calculate base points based on performance band
6. **Additional Points**: Calculate additional points within band
7. **Points Earned**: Final calculation = Base Points + Additional Points
8. **Unit Conversion**: Apply input/output unit transformations

### **Complex Logic Requirements**
- Nested conditional logic for 6 performance bands
- Dynamic YTD threshold calculations
- Time intelligence for fiscal year aggregations
- Boolean flag handling for measure types and frequencies
- Error handling for blank/missing values
- Performance optimization for real-time calculation

This mapping provides the foundation for Phase 1 AI-assisted Power BI model development.