Welcome to the dbt-shiba-ecommerce wiki!

Data Pre-processing

For data pre-processing process, I break down into 4 steps as follows:

Step 1 - Create a BigQuery project
[Google Cloud BigQuery](https://cloud.google.com/bigquery) is one of Google Cloud Platform (GCP) services. If you have a Gmail account, you can create a BigQuery account by signing in with your google account.

Once you signed in your BigQuery account, please follow these steps to create a BigQuery project:
1. Go to the [BigQuery Console](https://console.cloud.google.com/bigquery)
2. Create a new project
3. Head back to the the BigQuery Console, and ensure your new project is selected. 

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/BigQuery_project_01.png" align="center" height="400"></a>

Step 2 - Create a data set 
Once you select your project name, click View Actions icon > Create data set. Then you name your data set as accordingly. 

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/create_dataset_01.png" align="center" height="400"></a>

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/create_dataset_02.png" align="center" height="400"></a>
Take note: Please take note of your project location because later on you will need to put it into your dbt `profiles.yml` config file. For example, I chose Singapore (asia-southeast1) as my data location.

Step 3 - Clean data & Import data
As mentioned in the `Readme. md` , the dataset I took is [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/olistbr/brazilian-ecommerce). However, for this project, I will not use olist_geolocation_dataset.csv. I will be using the rest of 8 `.csv` files.

When you load data to BigQuery from `.csv` files, the maximum file size is 10MB. So what I did is to trim a couple of rows so that all files are under 10 mb before the upload.

We will take an example of uploading the `olist_customers_dataset.csv` first.
In your newly created dataset, click Create Table > Upload from csv files > Name your table > Auto schema detect. See the image below (success).

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_customers_create.png" align="center" height="400"></a>
Create `customers` table.

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_customers_preview.png" align="center" height="400"></a>
`Customers` table in preview

Another example is with `olist_order_items_dataset.csv`. 
Upload the same as previously. 

- Now you see the problem at order_items_v2 is having null values (image). Click the last page you see values as normal. This is caused by not cleaning csv files in the beginning leading to empty rows. Based on my experience, the best practice is before uploading to BigQuery, you should open csv file in your code editor (example: I use VSCode (image)) to check if there are any empty rows in your csv file because empty rows will cause null values as shown in the table when you import.

- Another problem is with data type: timestamp.
The correct date time format in BigQuery is yyyy/mm/ddd hh:mm:ss. 
But here the date time imported is wrong. In the column shipping_limit_date, it is written as 00dd/mm/yy hh:mm:ss (0018-01-18 02:48:00 UTC). You will need to change the date format in excel. Please refer to the image below on how I did.

Third example is with `olist_order_reviews.csv`
This file has special characters (for example "") in the column text. Therefore when you import this file, you will need to tick "Allow quoted newlines" under Advanced options; otherwise it appear the error executing job.
(image)

The last example is with product_translation file
When I was loading this file, I encountered this problem. When you create a BigQuery table from Google Sheets and get incorrect column names such as string_field_x like shown in the image below:
(image)

This seems to be the error from BigQuery. 

One workaround to resolve this is adding a dummy integer column in your sheet, like:

then you will see that column names are recognised correctly:

Then you can remove that column by creating a new table using CTAS and except, like:
create table `project_id.dataset.table` as
SELECT * except(int_field) FROM `project_id.dataset.table_ext`


