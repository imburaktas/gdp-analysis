# Top 10 Largest Economies - GDP Analysis 🌍

A data engineering project that extracts, processes, and analyzes GDP data for the world's top 10 largest economies using web scraping and Python data analysis libraries.

## 📋 Project Overview

This project demonstrates web scraping and data manipulation techniques to extract economic data from Wikipedia and transform it into a clean, analysis-ready format. The data is sourced from the International Monetary Fund (IMF) GDP rankings.

## 🎯 Objectives

- Extract GDP data from Wikipedia using Pandas web scraping
- Process and clean tabular data using DataFrames
- Transform GDP values from Million USD to Billion USD
- Round numerical values to 2 decimal places using NumPy
- Export cleaned data to CSV format

## 🛠️ Technologies Used

- **Python 3.8+**
- **Pandas** - Data manipulation and web scraping
- **NumPy** - Numerical operations and rounding
- **Jupyter Notebook** - Interactive development environment

## 📊 Data Source

The data is extracted from:
```
https://web.archive.org/web/20230902185326/https://en.wikipedia.org/wiki/List_of_countries_by_GDP_%28nominal%29
```

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8 or higher installed on your system.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/gdp-analysis.git
cd gdp-analysis
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook GDP_Analysis.ipynb
```

## 📁 Project Structure

```
gdp-analysis/
│
├── GDP_Analysis.ipynb          # Main Jupyter notebook
├── Largest_economies.csv       # Output CSV file (generated)
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
└── .gitignore                  # Git ignore file
```

## 💻 Usage

1. Open `GDP_Analysis.ipynb` in Jupyter Notebook
2. Run all cells sequentially (Cell → Run All)
3. The script will:
   - Extract data from the Wikipedia page
   - Clean and transform the data
   - Generate `Largest_economies.csv` file

## 📈 Output

The project generates a CSV file (`Largest_economies.csv`) containing:
- **Country**: Name of the country
- **GDP (Billion USD)**: GDP value in billions, rounded to 2 decimal places

## 🔍 Key Features

- **Automated Web Scraping**: Extracts data directly from online sources
- **Data Cleaning**: Removes unnecessary columns and rows
- **Type Conversion**: Ensures proper data types for calculations
- **Unit Conversion**: Converts Million USD to Billion USD
- **Precision Control**: Rounds values to 2 decimal places
- **Export Functionality**: Saves results to CSV for further analysis

## 📝 Code Highlights

```python
# Extract tables from webpage
tables = pd.read_html(URL)
df = tables[3]

# Convert Million to Billion USD
df['GDP (Million USD)'] = df['GDP (Million USD)'].astype(int)
df[['GDP (Million USD)']] = df[['GDP (Million USD)']] / 1000
df[['GDP (Million USD)']] = np.round(df[['GDP (Million USD)']], 2)
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)

## 🙏 Acknowledgments

- Data source: Wikipedia and International Monetary Fund (IMF)
- Inspired by real-world data engineering challenges

## 📧 Contact

For questions or feedback, please open an issue or contact me directly.

---

⭐ If you found this project helpful, please give it a star!