# Pengenalan Print dan Alur Eksekusi

## Alur Eksekusi
Alur eksekusi adalah urutan instruksi atau pernyataan yang dieksekusi dalam sebuah program komputer. Dalam konteks pemrograman bahasa java urutan pengeksekusian code dimulai dari atas ke bawah dan dimulai dari program `main`.

## Perintah Print pada Java
Perintah `print` dalam digunakan untuk menampilkan teks atau output ke layar konsol. Dalam pemrograman bahasa JAVA terdapat tiga perintah print yang ketiganya memiliki fungsinya masing-masing.

### 1. println
`println` adalah metode untuk menampilkan output ke layar konsol yang mana metode ini menambahkan enter untuk baris setelahnya. Sederhananya `println` berati ia menambahkan `\n` diakhir programnya, sehingga output yang muncul setelahnya akan berada di baris yang berbeda.
### 2.print
Digunakan untuk mencetak teks atau nilai tanpa memberikan baris baru di akhir output. Ini berarti setiap pemanggilan print akan menghasilkan output yang ditampilkan secara berurutan di baris yang sama.
### 3.printf (print format)
Metode dalam bahasa pemrograman Java yang digunakan untuk mencetak teks atau nilai dengan format tertentu ke layar.

## Contoh Program
### CODE
````
public class Main
{
    // method
    public static void main(String[] args)
    {
        // eksekusi pertama
        System.out.println("Ini baris Pertama"); // satu baris ini adalah statement yg diakhiri dgn titik koma
        // eksekusi ke-2
        System.out.print("Ini adalah baris ke 2, ");
        // eksekusi ke-3
        System.out.print("ini juga baris ke 2, ");
        // eksekusi ke -4
        System.out.println("Ini masih baris ke 2");
        // eksekusi ke-5
        System.out.println("Ini adalah baris ke 3");
        // eksekusi ke-6
        System.out.print("Ini adalah baris ke 4");
        // eksekusi ke-7
        System.out.print("\nIni adalah baris ke 5\n");
        // eksekusi ke-8
        System.out.printf("Ini adalah baris ke %d", 6);
    }
}
````
### OUTPUT
````
Ini baris Pertama
Ini adalah baris ke 2, ini juga baris ke 2, Ini masih baris ke 2
Ini adalah baris ke 3
Ini adalah baris ke 4
Ini adalah baris ke 5
Ini adalah baris ke 6
````

