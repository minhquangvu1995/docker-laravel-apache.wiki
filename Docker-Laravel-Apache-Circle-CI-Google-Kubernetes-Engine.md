# **Docker Laravel Apache Circle CI Google Kubernetes Engine**
## I. Docker Laravel Apache
#### 1. First, you must go to github of Laravel project and clone code to local computer
[https://github.com/laravel/laravel ](https://github.com/laravel/laravel )
#### 2. Because the code when you pull in is always the latest, you can change branch code which you want
![image](https://user-images.githubusercontent.com/18360066/169940979-f09b7d5f-07c8-46d3-836b-b569cec4a294.png)
#### 3. Run `composer install`, create file .env from .env.example, run `php artisan key:generate`
#### 4. Run `php artisan serve` for check and it’s okay!
#### 5. Create folder **dockerfile** in project, in folder create file name Dockerfile, and create file config apache same in the picture
![image](https://user-images.githubusercontent.com/18360066/169942216-11ed9dc7-6a2b-4211-ad59-4b1a69c90fb5.png)
#### 6. Content in file .conf
```
<VirtualHost *:80>
  DocumentRoot /app/docker-laravel-apache-gke/public

  <Directory /app/docker-laravel-apache-gke/public>
    AllowOverride All
    Options Includes FollowSymLinks
    Require all granted
  </Directory>

  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
#### 7. Content in file Dockerfile, you can change version php if you want
[https://github.com/minhquangvu1995/docker-laravel-apache-gke/blob/master/dockerfile/Dockerfile](https://github.com/minhquangvu1995/docker-laravel-apache-gke/blob/master/dockerfile/Dockerfile)
#### 8. Create a new repository and push code on that repository on github
![image](https://user-images.githubusercontent.com/18360066/169943904-4f4ee4d9-e1a1-4763-b701-69da091a42c3.png)

***

## II. Circle Ci + Google Kubernetes Engine
#### 1. First, you must go to [https://cloud.google.com/](https://cloud.google.com/) and `Get start for free`  
#### 2. Create a new project
![image](https://user-images.githubusercontent.com/18360066/169964403-14459651-2325-4afa-a114-0f3578ed4128.png)
![image](https://user-images.githubusercontent.com/18360066/169964913-6886dece-f75a-449b-85ff-cba18a66a263.png)
#### 3. In navigation bar on left, find `Kubernetes Engine` and choose `Clusters`, enable `Kubernetes Engine API`
![image](https://user-images.githubusercontent.com/18360066/169965468-975ad48d-80ac-45ed-8ab7-fa979c38399a.png)
#### 4. Create Cluster and after success
![image](https://user-images.githubusercontent.com/18360066/169968873-cae00b8e-5235-4aac-8d43-2f5632cf2a03.png)
![image](https://user-images.githubusercontent.com/18360066/169968593-ed22a37f-417c-4c85-bc6c-92b380e20cef.png)


#### 9. Go to [https://circleci.com/](https://circleci.com/) and Log In with GitHub 
#### 10. After login success, in navigation bar on left, click `Projects`, after find your project and click `Set Up Project`
![image](https://user-images.githubusercontent.com/18360066/169950274-851e05c5-e96a-48bb-9b21-75b702c3da9c.png)
#### 11. You will see popup select .circleci/config.yml appear, click lines "Fast", next step same in the picture
![image](https://user-images.githubusercontent.com/18360066/169950905-af5b5ffd-bb5b-4306-89c4-c9c3f4551d4d.png)
![image](https://user-images.githubusercontent.com/18360066/169960540-ea42e299-4900-403a-936a-88ae5b9302aa.png)
#### 12. You can refer content this example file, copy and change code fit with your config.yml
[https://github.com/minhquangvu1995/docker-laravel-apache/blob/master/.circleci/config.yml](https://github.com/minhquangvu1995/docker-laravel-apache/blob/master/.circleci/config.yml)
#### 13. Click commit and run, you will see your pipeline status `Running`
![image](https://user-images.githubusercontent.com/18360066/169962386-d5612de2-2128-47cd-8cdb-73e461a29b3f.png)

