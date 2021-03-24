# Histogram

A histogram is basically used to represent data provided in a form of some groups. It is an accurate method for the graphical representation of numerical data distribution. It is a type of bar plot where the X-axis represents the bin ranges while the Y-axis gives information about frequency.

# Project Description:

Generating a Histogram of the size of news articles under the news category ‘US politics’.

# Dataset used:

https://www.kaggle.com/nzalake52/new-york-times-articles

# Steps to be followed for plotting histogram

### Importing required libraries like pandas, nltk(stopwords)

### Mounting google drive for reading text file to perform multiple operations

![](https://user-images.githubusercontent.com/77810354/112323420-c774fc00-8c7f-11eb-99a6-4c2b7ade24e8.PNG)


### Uploading the NY times text file in the path 

![](https://user-images.githubusercontent.com/77810354/112323436-c93ebf80-8c7f-11eb-9fd9-c075a95e2947.PNG)

## Steps to read the text file for extracting words and storing the text in list

1.Reading the data in the NY times text file which is in the path /content/drive/MyDrive/Warm-up Project_Prin of Big Data Mgmt/nytimes_news_articles.txt

2. Adding the text to CSV file to perform operations.

3.Initialized variable new_list(list) for storing all the data from the text file in the form of a list.

4.Initialized count(int) variable for storing the word count

5.Initialized  first_url(int) vairaible for extracting the URLs
 
6.Initialized current_doc(string) variable for storing the text in the form of string

7.Initialized  lines_list(list) for storing the text in the form of a list

8.Appending the list of data(URL wise) using for loop 

![](https://user-images.githubusercontent.com/77810354/112347694-14af9880-8c95-11eb-82e5-588a2442ecd6.PNG)

### Created column doc_data for storing the text in the form of list

![](https://user-images.githubusercontent.com/77810354/112323424-c80d9280-8c7f-11eb-8669-423851a75f70.PNG)

### Stopwords downloaded from the nltk package and stored in stop(list) variable

![](https://user-images.githubusercontent.com/77810354/112323435-c93ebf80-8c7f-11eb-8f7d-49374bdd0b32.PNG)

### Displaying Stopwords

![](https://user-images.githubusercontent.com/77810354/112323427-c80d9280-8c7f-11eb-969b-9fb50fe8fb25.PNG)

### Removing stop words from the list in the article file

![](https://user-images.githubusercontent.com/77810354/112323428-c8a62900-8c7f-11eb-9498-2509ec9bc06e.PNG)

![](https://user-images.githubusercontent.com/77810354/112323429-c8a62900-8c7f-11eb-93db-295c839b1347.PNG)

![](https://user-images.githubusercontent.com/77810354/112323430-c8a62900-8c7f-11eb-92f5-554288fa3d1f.PNG))

Plotting the Histogram size of news articles with a number of words in each article belongs to the US Politics using pandas object. DataFrame The pandas object holding the data.

![](https://user-images.githubusercontent.com/77810354/112323432-c93ebf80-8c7f-11eb-8963-d75f33d6e2ed.PNG)