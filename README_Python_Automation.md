# SA INVENTORY DATA CLEANING AUTOMATION

## Quick Start Guide

\---

## PROJECT FILES

1. **SA\_Inventory\_Cleaning\_Automation.ipynb** - Main Google Colab notebook
2. **messy\_inventory\_SouthAfrica.csv** - Sample messy data (input)
3. **Python\_Automation\_Portfolio\_Description.md** - Upwork portfolio writeup
4. **This README** - Usage instructions

\---

## HOW TO USE THIS PROJECT

### Option 1: Google Colab (Recommended)

1. **Upload notebook to Google Colab:**

   * Go to https://colab.research.google.com/
   * Click "File" → "Upload notebook"
   * Select `SA\_Inventory\_Cleaning\_Automation.ipynb`
2. **Upload your data:**

   * Click folder icon in left sidebar
   * Upload `messy\_inventory\_SouthAfrica.csv`
   * OR upload your own messy CSV file
3. **Run the notebook:**

   * Click "Runtime" → "Run all"
   * OR run cells one by one (Shift + Enter)
4. **Download outputs:**

   * `SA\_Inventory\_Clean\_Report.xlsx` (Excel report)
   * `inventory\_analysis\_dashboard.png` (Charts)

**Total time: \~2 minutes**

\---

### Option 2: Local Jupyter Notebook

1. **Install requirements:**

```bash
pip install pandas numpy openpyxl matplotlib seaborn jupyter
```

2. **Launch Jupyter:**

```bash
jupyter notebook
```

3. **Open the .ipynb file and run all cells**

\---

## WHAT THE AUTOMATION DOES

### Input:

Messy CSV file with:

* Mixed date formats
* Inconsistent prices (R, ZAR, spaces)
* Duplicates
* Missing values
* Capitalization issues
* Typos and variations

### Processing:

1. **Data Quality Assessment** - Identifies all issues
2. **Data Cleaning** - Standardizes everything
3. **Validation** - Verifies improvements
4. **Analysis** - Generates business insights
5. **Visualization** - Creates charts
6. **Export** - Produces Excel report

### Output:

* Clean CSV dataset
* Excel report (5 sheets)
* Visual dashboard (PNG)
* Summary statistics

**Time: 30 seconds automated (vs 4-6 hours manual)**

\---

## CUSTOMIZING FOR YOUR DATA

### 1\. Update File Name (Cell #2)

```python
df\_messy = pd.read\_csv('YOUR\_FILE\_NAME.csv')
```

### 2\. Modify Mapping Dictionaries (Cell #5)

Add your specific variations:

```python
location\_mapping = {
    'Your Variation 1': 'Standard Name 1',
    'Your Variation 2': 'Standard Name 2',
}
```

### 3\. Adjust Column Names

If your CSV has different columns, update throughout:

```python
# Change from:
df\_clean\['Office\_Location']

# To:
df\_clean\['Your\_Column\_Name']
```

\---

## BUSINESS VALUE

**Time Savings:**

* Manual: 4-6 hours/month
* Automated: 30 seconds
* **Annual savings: 60 hours**

**Cost Savings:**

* 60 hours × R500/hour = **R30,000/year**

**Quality Improvements:**

* 85%+ data quality improvement
* 100% duplicate removal
* Consistent formatting
* Ready for analysis

**ROI:**

* Development cost: \~R15,000
* Payback period: 6 months
* 2-year ROI: 300%

\---

## FOR UPWORK CLIENTS

### What You Get:

1. **Custom Automation Script**

   * Tailored to your data format
   * Handles your specific issues
   * Reusable monthly
2. **Professional Reports**

   * Clean dataset
   * Multi-sheet Excel
   * Visual dashboards
   * Business insights
3. **Complete Documentation**

   * Usage instructions
   * Code comments
   * Customization guide
4. **Support**

   * Initial setup assistance
   * Training session
   * Bug fixes (30 days)

### Pricing:

* **Basic** ($300-400): Simple cleaning, 1 output format
* **Standard** ($500-700): Complex cleaning, Excel + charts
* **Advanced** ($800-1200): Integration, scheduling, dashboards



## DEMO DATA

The included `messy\_inventory\_SouthAfrica.csv` contains:

* **525 records** from SA office supply company
* **5 locations:** JHB, CPT, DBN, PTA, PE
* **6 suppliers:** Makro, Incredible Connection, Waltons, etc.
* **11 columns:** Asset ID, Item, Category, Date, Price, etc.
* **Multiple issues:** Perfect for demonstrating cleaning capabilities

**Use this as a template for your own data!**

\---

## CONTACT

**Questions? Need customization?**

**Email:** kgosimore26@gmail.com  
**LinkedIn:** linkedin.com/in/kgosimore-kgosimorea84729238  

**Available for:**

* Custom automation development
* Data cleaning projects
* Report automation
* Training and support

\---

## LICENSE

This code is provided as a portfolio demonstration.  
For commercial use, please contact for licensing.

\---

**Built with ❤️ in Python | Automated data cleaning for smarter business decisions**

