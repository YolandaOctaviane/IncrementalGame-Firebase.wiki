Welcome to the IncrementalGame-Firebase wiki!
# Technical Design Document
Incremental Game

## Content version history


## Table of Content

## 1. Introduction
Incremental Game, atau bisa disebut juga Game Clicker, adalah video game yang game playnya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali, bahkan mengklik menjadi tidak perlu di beberapa titik, karena game tersebut dimainkan sendiri, termasuk saat pemain tidak ada, maka game ini disebut idle.

### 1.1. Purpose & Objective
Incremental ditargetkan untuk pemain casual agar dapat dimainkan di sela-sela aktifitas para pemain. 
Target utama dalam game ini adalah untuk mendapatkan coin sebanyak-banyaknya dengan cara mengklik/tap dengan menggunakan dan mengupgrade kemampuan yang tersedia.

### 1.2. Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
•	Klik/tap untuk menambah gold (Tap to collect gold)
•	Menambah gold secara otomatis sesuai modifiernya ( Auto Collect Gold)
•	Membuka dan mengupgrade kemampuan pemain (Unlock Resource)
•	Membuat penyimpanan cloud dan local

##  2. Technical Overview
### 2.1. Target System Requirements
* Platform/OS: Android 4.1 API level 16
* RAM: 512MB

### 2.2. Tools Used


### 2.3. Engines & Middleware
Game ini akan dibuat menggunakan Unity2D game engine dan Database yang digunakan menggunakan Firebase.

### 2.4. File Format
### 2.5. Technical Code
#### 2.5.1. Technical specification

## 3. Technical Feature
### 3.1. Unlock Resource
Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada harga resource yang belum dibuka, maka player dapat membuka (unlock) resource tersebut.

#### 3.1.1. Implementation 1 – Active/Deadactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.
    
#### 3.1.2. Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya

### 3.2. Tap to Collect Gold
#### 3.2.1. Implementation 1 –    
#### 3.2.2. Selected Implementation

### 3.3. Auto Collect Gold
#### 3.3.1. Implementation 1 –    
#### 3.3.2. Selected Implementation

### 3.4. Save data local
#### 3.4.1. Implementation 1 –  
#### 3.4.2. Selected Implementation

### 3.5. save data cloud
#### 3.5.1. Implementation 1 –  
#### 3.5.2. Selected Implementation

## 4. Technical Design
### 4.1. Class Diagram
### 4.2. Activity Diagram

## 5. Administrative Data
### 5.1. Firebase

## 5. Other Notes
Modul ini digunakan untuk mengimplementasikan game Incremental Tugas Studi independent Agate