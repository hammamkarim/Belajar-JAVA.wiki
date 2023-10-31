# Variabel, Assignment dan Deklarasi

## Variabel
Variabel adalah salah satu konsep dasar dalam pemrograman yang memungkinkan untuk menyimpan dan memanipulasi nilai dalam suatu program. Variabel mengacu pada nama / suatu lokasi yang digunakan untuk menyimpan data. Dalam konteks permrograman Java, variabel memiliki tipe data yang berbeda, seperti int (untuk angka bulat), double/float (untuk angka desimal), boolean (untuk nilai benar atau salah), dll. 

## Assigment 
Assigment variabel adalah suatu tindakan untuk memberikan nilai kepada suatu variabel. Assigment adalah proses dimana kita menginisialisasi / memperbarui nilai yang disimpan pada suatu variabel. Untuk melakukan assignment variabel, kita bisa menggunakan operator `=`.

![image](https://github.com/hammamkarim/Belajar-JAVA/assets/114963944/cee839c7-82c2-40af-8d7a-c75439293cbf)


## Deklarasi
Deklarasi variabel adalah suatu tindakan untuk mendefinisikan variabel dengan menentukan tipe data yang akan digunakan dan memberikan nama variabel tersebut. Setiap variabel harus dideklarasikan terlebih dahulu sebelum diinisialisasi. Penamaan variabel tidak boleh menggunakan nama yang sudah diboking oleh JAVA.

![image](https://github.com/hammamkarim/Belajar-JAVA/assets/114963944/35f7c800-b32b-4fb5-b2ea-9fc069229b8c)

## Implementasi

### Code
````
package com.tutorial;

public class Main
{
    public static void main (String[] args) {
        // Membuat variabel
        // assignment
        int x = 10; // inisialisasi variabel x dengan nilai 10
        int y = 11; // inisialisasi variabel y dengan nilai 11
        System.out.println("Nilai x = " + x); // mencetak nilai dari variabel x ke konsol
        System.out.println("Nilai y = " + y);

        x = 20; // nilai variabel x diubah menjadi 20
        System.out.println("Nilai variabel x setelah diubah = " + x);

        // delarasi
        // membuat variabel tanpa memberi nilai hanya diberi tipe data

        int z; // deklarasi variabel z dengan tipe data integer
        z = 30; // variabel z diberi nilai = 30
        System.out.println("Nilai z =" + z); // mencetak nilai variabel z
    }
}

// variabel adalah tempat untuk kita menaruh data / nilai
// x = nama variabelnya / identifier
// penamaan variabel tidak boleh menggunakan nama yg sudah diboking oleh java
````

### Output
````
Nilai x = 10
Nilai y = 11
Nilai variabel x setelah diubah = 20
Nilai z =30
````