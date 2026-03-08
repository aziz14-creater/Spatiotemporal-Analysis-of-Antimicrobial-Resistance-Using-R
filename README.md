# Spatiotemporal-Analysis-of-Antimicrobial-Resistance-Using-R
Antimicrobial resistance (AMR) is a critical global health threat, undermining antibiotic efficacy and escalating treatment failure risks. This project leverages the R programming language to conduct an epidemiological analysis of bacterial resistance trends using a simulated microbiology surveillance dataset.

By integrating variables such as patient demographics (age, gender), hospital settings (ward type), and clinical factors (bacterial species, antibiotic susceptibility), the study provides a comprehensive overview of resistance dynamics. The methodology employs diverse statistical and visualization techniques to transform raw data into actionable insights:

Descriptive Statistics & Visualization: Bar charts and histograms illustrate bacterial distribution and demographic patterns, while pie charts quantify resistance proportions.

Antibiogram Mapping: Heatmaps are utilized to visualize complex interactions between specific bacterial species and antibiotic classes.

Temporal Analysis: Time-series evaluations identify shifting resistance trends across different years, highlighting emerging patterns of concern.

Beyond descriptive analysis, the project implements predictive modeling, utilizing logistic regression and machine learning algorithms to pinpoint key factors associated with resistance. This approach demonstrates the power of R in epidemiological research, offering a robust framework for surveillance. Ultimately, these data-driven insights support clinical decision-making and public health strategies aimed at mitigating the spread of AMR.

# Methods

The dataset was analyzed using R for descriptive epidemiological analysis. 
Visualization techniques included bar charts, histograms, pie charts, and heatmaps 
to explore bacterial distribution and antibiotic resistance patterns.
Logistic regression was applied to evaluate factors associated with resistance.

Source Code 
#Step-01 Importing and Load data (.csv file)
read.csv("amr_dataset.csv")
data <- read.csv("amr_dataset.csv")
View(data)

# Step-02 Data Cleaning 
data$Result <- factor(data$Result)
data$Bacteria <- factor(data$Bacteria) 
# (Logic: Why? Statistics requires categorical Variables as factor without this,models behave incorrectly)

# Step-03 Descriptive Epidemiology (Bacterial Distribution)
table(data$Bacteria)
# (Epidemiological Logic: Population-->Distribution-->Risk)

# Step-04 Resistance Rate
prop.table(table(data$Result))
# Logic: This calculate the prevalence resistance 

# Step-05 Advance Visualization
library(ggplot2)

# 1 Bar Chart (Most Common Bacteria)
ggplot(data, aes(x=Bacteria)) +
  geom_bar() # Used for categorical frequencies

# 2 Histogram (age distribution)
ggplot(data, aes(x=ge)) + 
  geom_histogram(binwidth = 2) #Used for continuous variable distribution 

# 3 Pie Chart (Resistance vs Sensitivity)
pie(table(data$Result)) # Shows proportion of resistance 

# 4 Trend Analysis
ggplot(data, aes(x=Year, fill=Result)) + 
  geom_bar(position="fill") # This reveals temporal AMR Trends

# Step-06 Heat-map (Anti-biogram) (hospitals uses this)
table_data <- table(data$Bacteria, data$Antibiotic)
heatmap(table_data) #Interpretation: Rows=>Bacteria, Columns=>antibiotics, Color=>resistance intensity

# Step-07 Logistic Regression (Real Research) Goal: Predict resistance 
model <- glm(Result ~ Age + Ward + Bacteria + Antibiotic, 
             data = data,
             family = binomial) # logic: glm() = Generalized Linear Model, binomial = Logistic Regression, Interpretation: Probability of Resistance 
summary(model)
exp(coef(model))
library(sjPlot)
plot_model(model, type = "pred", terms = "age")

# Step-08 Machine Learning Model 
library(randomForest)
model <- randomForest(Result ~ Age + Bacteria + Antibiotic + Ward,
                      data = data) # randomForest is widely used in Epidemiology in Machine Learning 

# Step-09 Publication Quality Figures
ggsave("amr_trend.png")


