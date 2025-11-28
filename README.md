# Data Visualization with Iris Dataset 🌸📊

A comprehensive data visualization project demonstrating various plotting techniques using the famous Iris flower dataset. This project showcases different types of charts and graphs to explore and understand the dataset through visual analysis.

## 📋 Project Overview

This project provides a complete data visualization workflow using the Iris dataset, one of the most popular datasets in machine learning and data science. It demonstrates various plotting techniques to explore relationships, distributions, and patterns in the data.

## 🌸 About the Iris Dataset

The Iris dataset contains measurements of 150 iris flowers from three different species:
- **Iris-setosa**
- **Iris-versicolor** 
- **Iris-virginica**

### Features:
- **Sepal Length** (cm)
- **Sepal Width** (cm)
- **Petal Length** (cm)
- **Petal Width** (cm)
- **Species** (categorical target variable)

## 📊 Visualizations Included

### 1. **Data Exploration**
- Dataset overview (`head()`, `tail()`)
- Data information and statistics (`info()`, `describe()`)
- Missing value analysis (`isnull().sum()`)

### 2. **Distribution Analysis**
- **Histogram (Single Feature)**: Distribution of species
- **Multiple Histograms**: Distribution of all numerical features

### 3. **Relationship Analysis**
- **Scatter Plot**: Relationship between sepal length and petal length
- **Box Plot**: Distribution of sepal length across different species
- **Bar Plot**: Average sepal length by species

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **matplotlib** - Basic plotting library
- **seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development environment

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/huzzi032/Data_visualization_model.git
   cd Data_visualization_model
   ```

2. **Download the Iris dataset**:
   - Place `iris.csv` in your project directory
   - Update the file path in the notebook if needed

3. **Run the notebook**:
   ```bash
   jupyter notebook "Data_Visualization (2).ipynb"
   ```

### Dataset Setup
Update the data loading path in the notebook:
```python
# Update this line with your dataset path
data = pd.read_csv('path/to/your/iris.csv')
```

## 📈 Visualization Types

### 1. Histogram Visualizations
```python
# Single feature histogram
plt.hist(data[column_name], bins=30, color='blue', edgecolor='black')

# Multiple histograms for all features
data.hist(bins=30, figsize=(15,10), color='green', edgecolor='black')
```

### 2. Scatter Plot
```python
# Relationship between two numerical features
plt.scatter(data[x_col], data[y_col], c="orange", s=40, alpha=0.7)
```

### 3. Box Plot
```python
# Distribution comparison across categories
sns.boxplot(x=x_col, y=y_col, hue=x_col, data=data, palette="pastel")
```

### 4. Bar Plot
```python
# Average values by category
sns.barplot(x=x_col, y=y_col, hue=x_col, data=data, palette="pastel")
```

## 🎨 Visualization Features

### Customization Elements:
- **Figure sizes**: Controlled with `figsize` parameter
- **Colors**: Various color schemes and palettes
- **Styling**: Custom edge colors, transparency (alpha)
- **Grid control**: Option to show/hide grids
- **Labels and titles**: Comprehensive labeling for clarity

### Color Schemes Used:
- Blue histograms with black edges
- Green multi-feature histograms
- Orange scatter plots
- Pastel color palette for seaborn plots

## 📁 Project Structure

```
data_visualization_model/
│
├── Data_Visualization (2).ipynb    # Main visualization notebook
├── README.md                       # Project documentation
├── iris.csv                        # Dataset (to be added)
└── .gitignore                      # Git ignore file
```

## 📊 Key Insights from Visualizations

### What you can learn:
1. **Species Distribution**: How balanced the dataset is across species
2. **Feature Distributions**: Shape and spread of each measurement
3. **Feature Relationships**: Correlations between sepal and petal measurements
4. **Species Differences**: How different species compare in measurements
5. **Outliers**: Identification of unusual data points

## 🔧 Customization Options

### Modifying Visualizations:
```python
# Change colors
plt.hist(data[column], color='your_color')

# Adjust figure size
plt.figure(figsize=(width, height))

# Modify bin count for histograms
plt.hist(data[column], bins=your_bin_count)

# Change scatter plot appearance
plt.scatter(x, y, c='color', s=size, alpha=transparency)
```

## 📋 Usage Instructions

1. **Load the notebook** in Jupyter or any compatible environment
2. **Update the dataset path** to point to your iris.csv file
3. **Run cells sequentially** to see each visualization
4. **Modify parameters** to experiment with different visual styles
5. **Add your own visualizations** using the provided templates

## 🔍 Analysis Workflow

1. **Data Loading**: Import and examine the dataset
2. **Data Overview**: Basic statistics and structure
3. **Quality Check**: Missing values and data types
4. **Distribution Analysis**: Individual feature patterns
5. **Relationship Exploration**: Feature interactions
6. **Comparative Analysis**: Species-based comparisons

## 📚 Learning Outcomes

After working through this project, you will understand:
- Basic data exploration techniques
- Different types of data visualizations
- When to use each visualization type
- How to customize matplotlib and seaborn plots
- Data storytelling through visualizations

## 🤝 Contributing

Feel free to contribute by:
- Adding new visualization types
- Improving existing plots
- Adding interactive visualizations
- Enhancing documentation

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👥 Author

Created as part of an AI/ML internship project focusing on data visualization techniques.

## 📞 Support

For questions or issues:
- Create an issue on GitHub
- Check that required libraries are installed
- Ensure dataset path is correctly configured

## 🔮 Future Enhancements

Potential improvements:
- Interactive plots with Plotly
- 3D visualizations
- Correlation heatmaps
- Advanced statistical plots
- Animated visualizations
- Dashboard creation with Streamlit

---

*This project demonstrates the power of data visualization in understanding patterns and relationships within datasets. Perfect for learning fundamental visualization techniques!*