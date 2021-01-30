# Java OOP

## Apa itu OOP?
OOP: sudut pandang dalam bahasa pemrograman (paradigma), berkonsep object

paradigma -> object oriented, functional, procedural dll.

istilah OOP -> Object & Class

## Object
- data yg isinya ada field/method/attributes atau method/function
- semua tipe data yg bukan primitif di java merupakan sebuah object

## Class
- blueprint/cetakan untuk membuat object
- berisi deklarasi semua properties atau function yang akan dimiliki object

￼
class : Person
object: Eko, Joko, Budi
Saat kita membuat object, maka object itu akan independen.

## Class
- membuat class menggunakan kata kunci Class
- format penamannya nya CamelCase
- nama file dan nama class harus sama

## Object
- hasil instantiasi dari class
- membuat object menggunakan kata new diikuti nama class nya dan ()

## Field
- ada yg bilang properties/attributes -> data yang disimpan dalam object
- sebelum dimasukkan datanya, harus di deklarasikan data apa aja yang mau kita simpan di classnya
- bikin field gajauh beda sama bikin variabel

## Manipulasi Field
- field dalam object bisa diubah, tergantung final atau bukan
- untuk mengaksesnya, kita cukup gunakan tanda titik dalam variabel nya lalu masukkan valuenya

## Method
- sama seperti field, harus di deklarasikan dalam classnya
- sama seperti method pada umumnya, bisa ditambahkan juga return value, parameter dan method overloading di dalam class
- untuk mengaksesnya, kita cukup gunakan tanda titik lalu nama methodnya

## Constructor
- saat kita membuat object, mirip seperti memanggil sebuah method
- constructor adalah method yang pertama kali dipanggil saat object pertama kali dibuat
- kita bisa ngasih parameter seperti method
- nama constructor harus sama dengan nama class
- bedanya tidak butuh kata kunci void dan return value
- ketika ada constructor dalam suatu class, makan saat memanggil pembuatan object menggunakan class tersebut, wajib memasukkan parameter yang dibutuhkan constructor nya

## Constructor Overloading
- sama kaya method, constructor pun bisa di overloading
- artinya kita bisa membuat constructor lebih dari satu asalkan tipe data parameter atau jumlah parameternya harus berbeda

## Memanggil Constructor Lain
- constructor bisa memanggil constructor yang lain 
- memudahkan inisialisasi data dengan berbagai kemungkinan
- ini dimungkinkan dengan cara menggunakan kata kunci this

## Variable Shadowing
- kejadian ketika terdapat 2 atau lebih nama variabel yang sama dalam suatu class
- misal: nama parameter di method sama dengan nama field di class
- saat terjadi hal ini, maka variabel di scope diatasnya tidak dapat diakses

## this Keyword
- kita bisa mengakses object saat ini menggunakan kata kunci this dari method atau constructor
- biasanya digunakan jika nama field nya sama dengan nama method parameter nya
- keyword ini juga bisa dibuat untuk mengakses method dari object tersebut
- keyword ini bisa mengatasi masalah variable shadowing

## Inheritance
- pewarisan adalah kemampuan untuk menurunkan sebuah class ke class lain
- kita bisa bikin class Parent dan class Child
- class Child cuma boleh punya satu class Parent, tapi satu class Parent bisa punya banyak class Child
- saat sebuah class diturunkan, maka semua field & method yang ada di class Parent akan otomatis ada di class Child
- untuk melalukan pewarisan, kita bisa menggunakan kata kunci extends lalu diikuti nama class Parent nya

## Method Overriding
- kemampuan mendeklarasikan ulang method yang sudah ada di class Parent ke class Child
- pas kita overriding methodnya, method di class Parent nya tidak bisa kita akses lagi
- saat melakukan method overriding , semuanya harus sama, yg bisa diubah hanya body si method nya

## super Keyword
- kata kunci super digunakan untuk mengakses method atau field class Parent dari class Child

## super Constructor
- kata kunci super juga bisa digunakan untuk mengakses constructor di class Parent
- syaratnya hanya bisa diakses di dalam constructor class Child 
- kalo ada class Parent punya constructor yang ada parameternya, maka class Child wajib akses constructor class Parent tersebut
- class Child hanya diwajibkan memanggil 1 constructor jika ada lebih dari satu constructor yang menggunakan paramater dalam class Parent

## Object Class
- di Java, setiap class yang kita buat otomatis bakal jadi turunan dari class Object meskipun gak kita tulis dia extends ke Object
- class Object adalah superclass untuk semua class yang ada di Java

## Polymorphism
- Polymorphism adalah kemampuan sebuah object untuk berubah menjadi bentuk lain
- memiliki hubungan erat dengan Inheritance
- ketika kita menerapkan polymorphism, kita hanya bisa mengakses method dan field yang class nya kita gunakan sebagai tipe data
- polymorphism pun bisa diterapkan ke dalam method parameter (method polymorphism)


## Type Check & Casts (Konversi Tipe Data)
- Casts bisa dipake ke tipe data yg bukan primitif
- Biar aman, sebelum casts, kita type check dulu (cek tipe datanya) dengan keyword instanceOf
- hasil cek dari instanceOf itu Boolean, klo true sesuai kalo false gak sesuai

## Variable Hiding
- masalah yg terjadi ketika nama field di class child sama dengan nama field di class parent
- field tidak bisa di override, ketika nama field yang sama dibuat ulang di class child, itu artinya variable hiding
- untuk mengatasinya, kita dapat menggunakan super keyword
- yang ngebedain variable hiding sama method overriding adalah saat object di casts:
    - method akan tetap mengakses method overriding
    - variable akan mengakses variable classnya
- tidak disarankan memberi nama variabel yang sama di class child

## Package
- pas bikin aplikasi kita pasti akan bikin banyak class
- java punya fitur package, fitur mirip folder, bisa nyimpen class-class disitu
- sama kaya folder, package juga bisa nested, caranya pake tanda titik
- pas nyimpen class dalam package kita wajib masukkin nama package nya di class

## Access Modifier
- adalah kemampuan membuat class, field, method, dan constructor dapat diakses drimana aja

| Modifier    | Class | Package | Subclass | World
| ----------- | ----- | ------- | -------- | -----
| public      | Y     | Y       | Y        | Y
| protected   | Y     | Y       | Y        | N
| no modifier | Y     | Y       | N        | N
| private     | N     | N       | N        | N

### Public Class
- bisa diakses darimana aja
- cuma bisa buat 1 public class di 1 file java
- nama public class harus sama dengan nama file

### Protected Class
- gabisa diakses dari package yang berbedaProtected Class 
Private Class
- cuma bisa diakses oleh class itu sendiri 

## Import
- kemampuan untuk menggunakan class yang berada di package yang berbeda
- syaratnya class nya harus public
- kita bisa mengimport semua class yang ada dalam suatu package dengan memakai *
- pengecualian -> semua class yang ada di package java.lang itu udah auto import, jadi String, Integer, Long dll. itu udah auto import

## Abstract Class
- abstract class artinya class itu gabisa langsung dibikin sebagi object, cuma bisa diturunkan
- supaya class jadi abstract class, kita cukup pakai keyword abstarct sebelum keyword class
- abstract class bisa kita gunakan sebagai kontrak untuk class child

## Abstract Method
- kita bisa bikin abstract method di dalam abstract class
- pas kita bikin abstract method, kita gaboleh ngisi block method nya
- artinya abstract method wajib di override di class child
- abstract method ini gakboleh pake access modifier private

## Getter & Setter

### Encapsulation
- memastikan data sensitif sebuah object tersembunyi dari akses luar
- supaya data objek tetap baik dan valid
- buat ngecapainya, biasanya kita bikin field menggunakan access modifier private, jadi gabisa diubah dari luar
- supaya data bisa diubah, kita buat method untuk ngubah dan dapetinn field tersebut

### Getter & Setter
- Di java, best practice dari encapsulation ini dinamakan getter and setter
- Getter itu function yang dibuat untuk mengambil data field
- Setter itu function untuk mengubah data field
- Dengan menambahkan getter & setter ini kita juga bisa menambahkan validasi yang dibutuhkan saat mengubah data

| Tipe Data	| Getter Method	| Setter Method
| --------------|---------------|---------------
| boolean	| isXxx()	| setXxx(boolean value)
| primitif	| getXxxx()	| setXxx(primitif value)
| Object	| getXxxx()	| setXxx(Object value)
















