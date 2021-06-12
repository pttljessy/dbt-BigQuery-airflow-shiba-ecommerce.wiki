**Welcome to the dbt-BigQuery-airflow-shiba-ecommerce wiki!**

For Data Pre-processing Process, I break down into 3 steps as follows.

## **Step 1 - Create a BigQuery project**

- [Google Cloud BigQuery](https://cloud.google.com/bigquery) is one of Google Cloud Platform (GCP) services. If you have a Gmail account, you can create a BigQuery account by signing in with your google account.

- Once you signed in your BigQuery account, please follow these steps to create a BigQuery project:
1. Go to the [BigQuery Console](https://console.cloud.google.com/bigquery)
2. Create a new project
3. Head back to the the BigQuery Console, and ensure your new project is selected. 

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/BigQuery_project_01.png" align="center" height="400"></a>

## **Step 2 - Create a data set**

- Once you select your project name, click View Actions icon > Create data set. Then you name your data set as accordingly. 

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/create_dataset_01.png" align="center" height="400"></a>

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/create_dataset_02.png" align="center" height="400"></a>

_Take note: Please take note of your project location because later on you will need to put it into your dbt `profiles.yml` config file. For example, I chose Singapore (asia-southeast1) as my data location._

## **Step 3 - Clean data & Import data**

- As mentioned in the `Readme.md` , the dataset I took is [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/olistbr/brazilian-ecommerce). However, for this project, I will not use olist_geolocation_dataset.csv. I will be using the rest of 8 `.csv` files.
- When you load data to BigQuery from `.csv` files, the maximum file size is 10MB. So what I did is to trim a couple of rows so that all files are under 10 mb before the upload.

### The first example is to upload `olist_customers_dataset.csv` file.

- In your newly created dataset, click Create Table > Upload from csv files > Name your table > Auto schema detect. See the image below (success).

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_customers_create.png" align="center" height="400"></a>

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_customers_preview.png" align="center"></a>

### The second example is with `olist_order_items_dataset.csv`. 

- Now you see the problem at the `order_items` table having null values. When you click the last page, you will see non-null values. The null values are caused by the empty rows in the `.csv` file. 

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_orderitems_error_nullvalues.png" align="center" height="400"></a>

- Hence, based on my experience, the best practice is to open `.csv` files in your code editor (example: I use VSCode (image)) to check if there are any empty rows, and delete all empty rows.

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_orderitems_error_nullvalues_debug.png" align="center" height="400"></a>

- The second problem is with data type: timestamp.
* The correct date time format in BigQuery is yyyy/mm/ddd hh:mm:ss. But here the date time imported is wrong. In the column shipping_limit_date, it is written as 00dd/mm/yy hh:mm:ss (0018-01-18 02:48:00 UTC). 

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_orderitems_error_timestamp.png" align="center" height="400"></a>

* Hence you will need to change the date format in excel. Please refer to the image below on how I did.

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_orderitems_error_timestamp_debug.png" align="center" height="400"></a>

### Third example is with `olist_order_reviews.csv` file.

- When you import this file as usual, you will see this error executing job.

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_orderreviews_create_error.png" align="center" height="400"></a>

- It is due to special characters (for example `""`) in the column text. Therefore when you import this file, you will need to tick "Allow quoted newlines" under Advanced options.

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_orderreviews_create.png" align="center" height="400"></a>

### The last example is with `product_category_translation` file

- When I create a BigQuery table from `product_category_translation` file, I get incorrect column names such as `string_field_x` like shown in the image below.

<a href="url"><img src="https://github.com/pttljessy/dbt-BigQuery-airflow-shiba-ecommerce/blob/main/images/table_categorytransEN_error_string_field0.png" align="center" height="400"></a>

- I did some research and it seems to be the error from BigQuery. [One workaround](https://medium.com/google-cloud/bigquery-create-table-from-google-sheets-causing-incorrect-column-names-string-field-0-134f6ecd3fc8) to resolve this is adding a dummy integer column (example: int_field) in your sheet, and you will see that column names are recognised correctly. After that, you can remove that column by creating a new table using this query.
create table `project_id.dataset.table` as
SELECT * except(int_field) FROM `project_id.dataset.table_ext`

Finally we are done with all 3 data pre-processing steps! I know it is not easy for a non-tech beginner, which is why I documented down every small steps, and highlighted my struggles and my workaround to help those non-tech beginners like me to learn faster.  

I am new to this data analytics space, so all feedbacks are always warmly welcomed :) If you like my content, check out my Medium for more articles about dbt, BigQuery, and Airflow!


