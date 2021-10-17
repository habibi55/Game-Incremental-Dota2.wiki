# Technical Design Document - Incremental Game

## Table Of Content
**[Content Version History](https://github.com/habibi55/Game-Incremental-Dota2/wiki/Chapter-9---TDD-Incremental-Dota2/_edit#table-of-content)** <br>
**Table of Content**


## 1. Introduction
Incremental Game merupakan sebuah casual game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk mempercepat progress. Game ini menggunakan elemen tap-tap yang menghasilkan gold untuk memperkaya player. 

### 1.1 Purpose & Objective
Incremental Game ditargetkan pada pemain yang sedang ingin meluangkan waktunya jika mereka telah menyelesaikan pekerjaannya. Target utama dalam game ini adalah untuk mengumpulkan uang sebanyak mungkin guna menaikkan level resource serta melakukan unlock ke resource yang lebih tinggi untuk bisa mendapatkan gold yang lebih banyak lagi.Elemen-elemen di dalam game yaitu berupa gold, role, dan level role. Jika pemain dapat mengumpulkan gold sebanyak-banyaknya maka pemain dapat mengunlock dan mengupgrade resources yang ada di dalam game yang telah disebutkan sebelumnya sekaligus membuka achievement.

### 1.2 Project Scope
Game ini mengimplementasikan fitur-fitur:
* Gold Increment by Tap & Auto
* Unlock and Upgrade Resource (Level and Role)
* Achievement for Unlock and Upgrade Resource
* Fitur Save/Load User progress secara local dan cloud

<br>

## 2.Technical Overview

### 2.1 Target System Requirements
* Platform/OS: Android 4.1 API level 16
* Memory: 1GB RAM

### 2.2 Tools Used

![Tool Used](https://github.com/habibi55/Image-TDD-Wiki/blob/master/2.2.png)

### 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine dan Firebase untuk Android/IOS platform

### 2.4 File Format
![File Format](https://github.com/habibi55/Image-TDD-Wiki/blob/master/2.4.png)

### 2.5 Technical Code
![Technical Code](https://github.com/habibi55/Image-TDD-Wiki/blob/master/2.5.png)

<br>

## 3. Technical Feature

### 3.1 Tap Screen
Melakukan tap pada screen tap area untuk menambahkan gold

* 3.1.1 Implementation 1 – Rect Transform <br>
Gameobject tapArea menggunakan komponen rect tranform sebagai area tap,

* 3.1.2 Implementation 2 – Text
Gameobject tapArea menggunakan komponen text sebagai animasi jumlah text yang ditambahkan

* 3.1.3 Selected Implementation
Rect tranform dari unity digunakan untuk membuat sebuah area dari canvas dan text dari unity digunakan untuk menampilkan text dari gameobject tersebut

### 3.2 Resource
Resource berupa level yang berisi komponen button untuk melakukan upgrade serta unlock resource

* 3.2.1 Implementation 1 – Button <br>
Gameobject resource berisi komponen button sebagai fungsi untuk melakukan upgrade dan unlock

* 3.2.2 Selected Implementation <br>
Button dari unity digunakan sebagai tombol trigger untuk menaikkan level atau unlock resource

## 3.3 Achievement <br>
Jika pemain melakukan unlock pada resource tertentu maka akan muncul achievement terkait resource yang terunlock

* 3.1.1 Implementation – Boolean, Enum <br>
Pada gameobject resource akan ada boolean false dan jika sudah melakukan unlock makan boolean tersebut akan true. Dan juga enum untuk mengetahui jenis resource apa yang harus muncul achievementnya terhadap value dari jenis resource

* 3.1.2 Selected Implementation <br>
Tipe data boolean berfungsi sebagai kondisi iya atau tidak sedangkan enum digunakan untuk implementasi pengecekan achievement mana yang harus ditampilkan terhadap value

<br>

## 4. Technical Design
### 4.1 Class Diagram

### 4.2 Activity Diagram

![Activity ](https://github.com/habibi55/Image-TDD-Wiki/blob/master/4.2.png)

<br>

## 5. Administrative Data
### 5.1 Server
![Server](https://github.com/habibi55/Image-TDD-Wiki/blob/master/5.1.png)

### 5.2 Database
![Database](https://github.com/habibi55/Image-TDD-Wiki/blob/master/5.2.png)

### 5.3 Project Account
![Project](https://github.com/habibi55/Image-TDD-Wiki/blob/master/5.3.png)

<br>

## 6. Reusable Codes
### 6.1 Progress Data Module
6.2.1 Description
Modul ini digunakan untuk mendaftar variabel apa saja yang perlu disimpan progressnya. Modul ini terdiri dari script UserProgressData.cs dan UserDataManager.cs

6.2.2 How to use
Tambahkan script UserProgressData.cs untuk mendata variabel apa saja yang perlu disimpan. Kemudian tambahkan UserDataManager.cs untuk mengatur loading user progress data dari local maupun cloud dengan bantuan firebase



