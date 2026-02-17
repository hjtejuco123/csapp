# K-Means Customer Clustering Documentation

## Overview

This application uses machine learning (k-means clustering) to automatically segment customers into distinct groups based on their age, income, and purchase behavior. The clustering script analyzes customer data and generates:

1. **Cluster Assignments** - Each customer is assigned to a specific cluster
2. **Cluster Names** - Auto-generated descriptive names (e.g., "High-Income Young Active")
3. **Statistical Summaries** - Comprehensive statistics for each cluster
4. **Business Recommendations** - Marketing strategies tailored to each cluster

**Implementation**: Pure PHP - no Python or external dependencies required!

## Prerequisites

### 1. XAMPP Running

Ensure XAMPP (Apache + MySQL) is running:
```bash
/Applications/XAMPP/xamppfiles/xampp start
```

Or use the XAMPP Control Panel.

### 2. Database Setup

Ensure the `cluster_metadata` table exists in your database:

```bash
# Navigate to the project directory
cd /Applications/XAMPP/xamppfiles/htdocs/csapp

# Run the SQL script (using MySQL command line)
mysql -u root -p customer_segmentation_ph < sql/create_cluster_metadata.sql
```

Or execute the SQL file through phpMyAdmin:
1. Open http://localhost/phpmyadmin
2. Select `customer_segmentation_ph` database
3. Click "Import" tab
4. Choose `sql/create_cluster_metadata.sql`
5. Click "Go"

That's it! No other dependencies needed.

## Running the Clustering Script

### Method 1: Web Interface (Easiest)

1. Navigate to http://localhost/csapp/
2. Log in (admin/password)
3. Click the **"Run Clustering"** button at the top of the page
4. A new window will open showing the clustering process in real-time
5. When complete, close the window and refresh the dashboard
6. Select **"By Cluster"** to view the results

### Method 2: Direct URL

Open in your browser:
```
http://localhost/csapp/run_clustering.php?clusters=5
```

Change the `clusters` parameter for different numbers:
```
http://localhost/csapp/run_clustering.php?clusters=4
http://localhost/csapp/run_clustering.php?clusters=6
```

### Method 3: Command Line

```bash
cd /Applications/XAMPP/xamppfiles/htdocs/csapp
php run_clustering.php 5  # 5 clusters
php run_clustering.php 4  # 4 clusters
```

**Recommendation:** Use 4-5 clusters for balanced segmentation.

The script will:
- Extract customer data from the database
- Perform k-means clustering with specified number of clusters
- Generate cluster names and descriptions
- Calculate comprehensive statistics
- Update `segmentation_results` and `cluster_metadata` tables
- Display a summary of results

### Expected Output

```
======================================================================
K-MEANS CUSTOMER CLUSTERING (PHP)
======================================================================
Timestamp: 2026-01-06 14:23:15
Number of clusters: 5
======================================================================

STEP 1: Extracting customer data...
✓ Extracted 10000 customer records

STEP 2: Running k-means clustering...
✓ Converged after 47 iterations
✓ Clustering complete

STEP 3: Calculating cluster statistics...
✓ Statistics calculated for 5 clusters

STEP 4: Updating database...
✓ Cleared existing segmentation results
✓ Inserted 10000 cluster assignments
✓ Cleared existing cluster metadata
✓ Inserted metadata for 5 clusters

======================================================================
CLUSTERING SUMMARY
======================================================================

Cluster 0: Budget Young Conservative
  Customers: 1,847
  Age: 24.3 (18-29)
  Income: $21,450 ($10,002-$29,987)
  Purchase: $1,234 ($502-$1,498)
  Gender: Female, Region: North

Cluster 1: Mid-Tier Middle-Aged Moderate
  Customers: 2,156
  Age: 38.7 (30-48)
  Income: $45,123 ($30,005-$59,992)
  Purchase: $2,045 ($1,502-$2,497)
  Gender: Male, Region: South

...

======================================================================
✓ Clustering complete! 5 clusters created.
======================================================================
```

## Viewing Results in Dashboard

After running the clustering script:

1. Navigate to http://localhost/csapp/
2. Log in with credentials (admin/password)
3. Select **"By Cluster"** from the segmentation dropdown
4. Click **"Show Results"**

You will see:

### 1. Basic Results Table
Standard cluster statistics (customer count, avg income, avg purchase, age range)

### 2. Cluster Characteristics (Cards)
- Descriptive cluster names
- Detailed descriptions
- Customer counts and percentages

### 3. Statistical Summaries (Table)
- Age ranges, average age
- Income statistics
- Purchase behavior metrics
- Dominant demographics (gender, region)

### 4. Cluster Feature Visualizations (Charts)

**Radar Chart:**
- Normalized comparison of age, income, and purchase across clusters
- Shows relative differences between clusters

**Grouped Bar Chart:**
- Side-by-side comparison of average income and average purchase
- Dual y-axis for better scale representation

**Scatter Plot:**
- Income vs Purchase Amount for all customers
- Color-coded by cluster
- Shows cluster separation and overlap

### 5. Business Recommendations (Cards)
- Marketing strategies tailored to each cluster
- Actionable recommendations
- Product positioning suggestions

## When to Re-Run Clustering

Consider re-running the clustering script when:

1. **Significant data growth** - After adding 10% or more new customers
2. **Seasonal changes** - Quarterly or semi-annually to capture trends
3. **Business strategy changes** - When targeting different customer segments
4. **Data quality improvements** - After cleaning or enriching customer data
5. **Different cluster counts** - Experimenting with 4, 5, or 6 clusters

**Note:** Re-running the script will:
- Clear existing cluster assignments
- Recalculate all cluster metadata
- Potentially change cluster labels (customers may move between clusters)

## Understanding Cluster Names

Cluster names are auto-generated using three dimensions:

### Income Category
- **Budget** - Income < $30,000
- **Mid-Tier** - Income $30,000 - $50,000
- **Affluent** - Income $50,000 - $70,000
- **High-Income** - Income > $70,000

### Age Category
- **Young** - Age < 30
- **Middle-Aged** - Age 30-44
- **Mature** - Age 45-59
- **Senior** - Age 60+

### Spending Category
- **Conservative** - Purchase < $1,500
- **Moderate** - Purchase $1,500 - $2,500
- **Active** - Purchase $2,500 - $3,500
- **Premium** - Purchase > $3,500

**Example:** "Affluent Mature Active" = Income $50k-$70k, Age 45-59, Purchase $2.5k-$3.5k

## Troubleshooting

### Error: "Database connection failed"

**Cause:** MySQL connection issues or incorrect credentials

**Solution:**
1. Verify XAMPP MySQL is running (check XAMPP Control Panel)
2. Start MySQL if needed:
   ```bash
   /Applications/XAMPP/xamppfiles/xampp startmysql
   ```
3. Check database credentials in `db.php`:
   ```php
   $host = 'localhost';
   $dbname = 'customer_segmentation_ph';
   $username = 'root';
   $password = '';  // Update if you have a password
   ```

### Error: "Table 'cluster_metadata' doesn't exist"

**Cause:** Database schema not created

**Solution:**
Run the SQL schema file:
```bash
mysql -u root -p customer_segmentation_ph < sql/create_cluster_metadata.sql
```

Or use phpMyAdmin to import `sql/create_cluster_metadata.sql`

### Error: "Call to undefined function..."

**Cause:** PHP version too old or missing extensions

**Solution:**
1. Check PHP version (need 7.0+):
   ```bash
   php -v
   ```
2. Ensure PDO MySQL extension is enabled in php.ini
3. Restart Apache after php.ini changes

### Script times out or shows blank page

**Cause:** PHP max_execution_time too low for large datasets

**Solution:**
The script automatically sets no time limit, but if issues persist:
1. Edit `php.ini` and increase:
   ```
   max_execution_time = 300
   memory_limit = 256M
   ```
2. Restart Apache

### Dashboard shows "No results" after clustering

**Cause:** Segmentation script ran but data not committed

**Solution:**
1. Check that the script completed successfully (no errors in output)
2. Verify data in database:
   ```sql
   SELECT COUNT(*) FROM segmentation_results;
   SELECT COUNT(*) FROM cluster_metadata;
   ```
3. Re-run the clustering script if counts are zero

### Visualizations not appearing

**Cause:** JavaScript errors or Chart.js loading issues

**Solution:**
1. Open browser console (F12) and check for errors
2. Verify internet connection (Chart.js loaded from CDN)
3. Clear browser cache and refresh page

## Technical Details

### Features Used for Clustering

The algorithm uses three numerical features:
- **age** - Customer age (years)
- **income** - Annual income ($)
- **purchase_amount** - Average purchase amount ($)

### Feature Normalization

All features are normalized using z-score normalization before clustering:
```php
$normalized_value = ($value - $mean) / $std_deviation
```

This ensures all features contribute equally to cluster formation regardless of their original scales.

### Algorithm Parameters

- **Algorithm:** K-Means (pure PHP implementation)
- **Initialization:** k-means++ (smart centroid initialization)
- **Max Iterations:** 300
- **Convergence Threshold:** 0.0001
- **Random Seed:** 42 (for reproducibility)

### Performance

For 10,000 customers:
- **Processing Time:** ~10-15 seconds (PHP)
- **Memory Usage:** ~64 MB
- **Database Updates:** ~2 seconds

For larger datasets:
- PHP handles up to 50,000 customers efficiently
- For 100,000+ customers, consider adjusting `memory_limit` in php.ini

## Advanced Usage

### Modifying Cluster Naming Logic

Edit `run_clustering.php` functions:
- `getAgeCategory()` - Customize age brackets
- `getIncomeCategory()` - Customize income brackets
- `getSpendingCategory()` - Customize spending brackets

Example:
```php
function getAgeCategory($avgAge) {
    if ($avgAge < 25) return "Gen Z";
    if ($avgAge < 40) return "Millennial";
    if ($avgAge < 55) return "Gen X";
    return "Boomer";
}
```

### Customizing Business Recommendations

Edit the `generateBusinessRecommendations()` function in `run_clustering.php` to add your own business rules and marketing strategies.

Example:
```php
// Add your custom recommendation logic
if ($avgIncome > 100000) {
    $recommendations[] = "Target with luxury brand partnerships";
}
```

### Adding More Features

To include additional numerical features, modify the `normalizeData()` and `euclideanDistance()` methods in the `KMeansClustering` class.

**Note:** Adding too many features may reduce cluster interpretability and increase processing time.

## Best Practices

1. **Run clustering during low-traffic periods** - Prevents database performance impact
2. **Backup data before re-clustering** - Allows rollback if needed
3. **Document cluster interpretations** - Add notes about what each cluster represents
4. **Monitor cluster stability** - Track how customers move between clusters over time
5. **Validate results** - Check if cluster assignments make business sense
6. **Test different k values** - Experiment with 4, 5, or 6 clusters to find optimal segmentation

## Support

For issues or questions:
1. Check this documentation first
2. Review the `run_clustering.php` script comments
3. Verify database and XAMPP status (Apache + MySQL running)
4. Check the main project CLAUDE.md file
5. Test with a smaller number of clusters if experiencing performance issues

## Related Files

- `run_clustering.php` - Main clustering script (pure PHP)
- `sql/create_cluster_metadata.sql` - Database schema
- `index.php` - Dashboard with visualizations
- `db.php` - Database connection configuration
- `CLAUDE.md` - Project overview
