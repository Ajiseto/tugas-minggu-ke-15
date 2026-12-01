
```java
import java.util.Scanner;

public class EvaluasiKecepatanInternet {

    static double hitungRataRata(double[] hasilUji,int jumlahGagal) {
        double totalKecepatan = 0;
        int jumlahBerhasil = 0;

        for (int i = 0; i < 5; i++) {
            if (hasilUji[i] != 0) {
                totalKecepatan += hasilUji[i];
                jumlahBerhasil++;
            }
        }

        if (jumlahBerhasil == 0) {
            return 0;
        }

        return totalKecepatan / jumlahBerhasil;
    }

    static String tentukanStatus(double rataRata) {
        if (rataRata >= 20) {
            return "LAYAK";
        } else {
            return "TIDAK LAYAK";
        }
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        double[] hasilUji = new double[5];
        int jumlahGagal = 0;

        for (int i = 0; i < 5; i++) {
            System.out.print("Masukkan hasil uji ke-" + (i + 1) + ": ");

            hasilUji[i] = input.nextDouble();

            if (hasilUji[i] == 0) {
                jumlahGagal++;
            }
        }

        double rataRata =
            hitungRataRata(hasilUji, jumlahGagal);

        String status = tentukanStatus(rataRata);

        System.out.println("\n=== HASIL EVALUASI INTERNET ===");
        System.out.println("Jumlah uji gagal: " + jumlahGagal);
        System.out.println("Rata-rata: " + rataRata + " Mbps");
        System.out.println("Status: " + status);

        input.close();
    }
}
```

ALGORITMA EvaluasiInternet

DEKLARASI:
    kecepatan[5] : array of real
    i : integer
    total : real
    rataRata : real

DESKRIPSI:
    total <- 0

    FOR i <- 0 TO 4 DO
        INPUT kecepatan[i]
        total <- total + kecepatan[i]
    ENDFOR

    rataRata <- total / 5

    OUTPUT "Hasil Pengujian Internet"
    FOR i <- 0 TO 4 DO
        OUTPUT kecepatan[i]
    ENDFOR

    OUTPUT "Rata-rata kecepatan: ", rataRata

    IF rataRata >= batasBaik THEN
        OUTPUT "Koneksi Internet Baik"
    ELSE
        OUTPUT "Koneksi Internet Kurang Baik"
    ENDIF

END ALGORITMA



```java
import java.util.Scanner;

public class RekapJamKerjaPegawai {

    static int cariJamTerbanyak(int[] jamKerjaPegawai) {
        int max = jamKerjaPegawai[0];

        for (int j = 1; j < 5; j++) {
            if (jamKerjaPegawai[j] > max) {
                max = jamKerjaPegawai[j];
            }
        }

        return max;
    }

    static String tentukanStatusLembur(int totalJam) {
        if (totalJam > 40) {
            return "LEMBUR";
        } else {
            return "TIDAK LEMBUR";
        }
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Masukkan jumlah pegawai: ");
        int jumlahPegawai = input.nextInt();

        String[] nama = new String[jumlahPegawai];
        int[][] jamKerja = new int[jumlahPegawai][5];
        int[] totalPerHari = new int[5];

        // Input data pegawai
        for (int i = 0; i < jumlahPegawai; i++) {

            System.out.print("Nama pegawai ke-" + (i + 1) + ": ");
            nama[i] = input.next();

            // Input jam kerja selama 5 hari
            for (int j = 0; j < 5; j++) {

                do {
                    System.out.print("Jam kerja hari ke-"
                                     + (j + 1) + ": ");

                    jamKerja[i][j] = input.nextInt();

                    if (jamKerja[i][j] < 0 ||
                        jamKerja[i][j] > 12) {

                        System.out.println(
                            "Jam tidak valid, ulangi!"
                        );
                    }

                } while (jamKerja[i][j] < 0 ||
                         jamKerja[i][j] > 12);

                totalPerHari[j] += jamKerja[i][j];
            }
        }

        // Rekap setiap pegawai
        System.out.println("\n=== REKAP PEGAWAI ===");

        for (int i = 0; i < jumlahPegawai; i++) {

            int totalJam = 0;

            for (int j = 0; j < 5; j++) {
                totalJam += jamKerja[i][j];
            }

            int jamTerbanyak =cariJamTerbanyak(jamKerja[i]);
            String status =tentukanStatusLembur(totalJam);

            System.out.println("\nNama: " + nama[i]);
            System.out.println("Total jam: " + totalJam);
            System.out.println("Jam terbanyak: " + jamTerbanyak);
            System.out.println("Status: " + status);
        }

        // Mencari hari dengan total jam tertinggi
        int max = totalPerHari[0];
        int hariTertinggi = 0;

        System.out.println("\n=== TOTAL JAM PER HARI ===");

        for (int j = 0; j < 5; j++) {

            System.out.println("Hari " + (j + 1)
                               + ": " + totalPerHari[j]);

            if (totalPerHari[j] > max) {
                max = totalPerHari[j];
                hariTertinggi = j;
            }
        }

        System.out.println("\nHari tertinggi: Hari " + (hariTertinggi + 1));
        System.out.println("Total jam tertinggi: " + max);

        input.close();
    }
}
```

ALGORITMA RekapJamKerja

DEKLARASI:
    jamKerja[pegawai][5] : array of integer
    i, j : integer
    total : integer

DESKRIPSI:
    FOR i <- 0 TO jumlahPegawai - 1 DO

        total <- 0

        OUTPUT "Pegawai ke-", i + 1

        FOR j <- 0 TO 4 DO

            REPEAT
                INPUT jamKerja[i][j]

                IF jamKerja[i][j] < 0 OR
                   jamKerja[i][j] > 12 THEN
                    OUTPUT "Input tidak valid"
                ENDIF

            UNTIL jamKerja[i][j] >= 0 AND
                  jamKerja[i][j] <= 12

            total <- total + jamKerja[i][j]

        ENDFOR

        OUTPUT "Total jam kerja: ", total

    ENDFOR

END ALGORITMA



```java
import java.util.Scanner;

public class RekapNilaiMahasiswa {

    static double hitungNilaiAkhir(
        double kuis,
        double uts,
        double uas,
        double rataTugas) {

        double NA = (0.35 * kuis) + (0.15 * uts) + (0.30 * uas) + (0.20 * rataTugas);

        return NA;
    }

    static String tentukanStatus(double NA) {

        if (NA > 50) {
            return "LULUS";
        } else {
            return "TIDAK LULUS";
        }
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        String nama;
        double kuis, uts, uas;
        double[] tugas = new double[5];

        double totalTugas;
        double rataTugas;
        double NA;

        String status;

        int jumlahMahasiswa = 0;
        int jumlahLulus = 0;
        int jumlahTidakLulus = 0;

        char tambah = 'y';

        while (tambah == 'y' || tambah == 'Y') {

            System.out.print("\nNama mahasiswa: ");
            nama = input.next();

            do {
                System.out.print("Nilai Kuis: ");
                kuis = input.nextDouble();

                if (kuis < 0 || kuis > 100) {
                    System.out.println("Nilai tidak valid, ulangi!");
                }

            } while (kuis < 0 || kuis > 100);

            do {
                System.out.print("Nilai UTS: ");
                uts = input.nextDouble();

                if (uts < 0 || uts > 100) {
                    System.out.println("Nilai tidak valid, ulangi!");
                }

            } while (uts < 0 || uts > 100);

            
            do {
                System.out.print("Nilai UAS: ");
                uas = input.nextDouble();

                if (uas < 0 || uas > 100) {
                    System.out.println("Nilai tidak valid, ulangi!" );
                }

            } while (uas < 0 || uas > 100);

            totalTugas = 0;

            for (int i = 0; i < 5; i++) {

                do {
                    System.out.print("Nilai Tugas ke-"+ (i + 1) + ": ");

                    tugas[i] = input.nextDouble();

                    if (tugas[i] < 0 || tugas[i] > 100) {
                        System.out.println("Nilai tidak valid, ulangi!");
                    }

                } while (tugas[i] < 0 || tugas[i] > 100);

                totalTugas += tugas[i];
            }

            rataTugas = totalTugas / 5;
            NA = hitungNilaiAkhir(kuis, uts, uas, rataTugas);
            status = tentukanStatus(NA);
            jumlahMahasiswa++;

            if (status.equals("LULUS")) {
                jumlahLulus++;
            } else {
                jumlahTidakLulus++;
            }

            
            System.out.println("\n=== HASIL NILAI ===");
            System.out.println("Nama: " + nama);
            System.out.println("Rata-rata tugas: " + rataTugas);
            System.out.println("Nilai akhir: " + NA);
            System.out.println("Status: " + status);

           
            System.out.print("\nTambah mahasiswa? (y/t): ");
            tambah = input.next().charAt(0);
        }

        System.out.println("\n=== REKAP NILAI MAHASISWA ===");
        System.out.println("Jumlah mahasiswa: " + jumlahMahasiswa);
        System.out.println("Jumlah lulus: " + jumlahLulus);
        System.out.println("Jumlah tidak lulus: " + jumlahTidakLulus);

        input.close();
    }
}
```


ALGORITMA RekapNilaiMahasiswa

DEKLARASI:
    nama : string
    kuis, uts, uas : real
    tugas[5] : array of real
    rataTugas : real
    nilaiAkhir : real
    totalMahasiswa : integer
    jumlahLulus : integer
    jumlahTidakLulus : integer
    i : integer
    pilihan : character

DESKRIPSI:

    totalMahasiswa <- 0
    jumlahLulus <- 0
    jumlahTidakLulus <- 0

    REPEAT

        INPUT nama

        REPEAT
            INPUT kuis
        UNTIL kuis >= 0 AND kuis <= 100

        REPEAT
            INPUT uts
        UNTIL uts >= 0 AND uts <= 100

        REPEAT
            INPUT uas
        UNTIL uas >= 0 AND uas <= 100

        rataTugas <- 0

        FOR i <- 0 TO 4 DO

            REPEAT
                INPUT tugas[i]
            UNTIL tugas[i] >= 0 AND tugas[i] <= 100

            rataTugas <- rataTugas + tugas[i]

        ENDFOR

        rataTugas <- rataTugas / 5

        nilaiAkhir <- HITUNG_NILAI_AKHIR(
            kuis, uts, uas, rataTugas
        )

        IF nilaiAkhir > 50 THEN
            OUTPUT "LULUS"
            jumlahLulus <- jumlahLulus + 1
        ELSE
            OUTPUT "TIDAK LULUS"
            jumlahTidakLulus <- jumlahTidakLulus + 1
        ENDIF

        totalMahasiswa <- totalMahasiswa + 1

        OUTPUT nama
        OUTPUT nilaiAkhir

        INPUT "Tambah mahasiswa? (y/t)"
        INPUT pilihan

    UNTIL pilihan = 't'

    OUTPUT "Total Mahasiswa: ", totalMahasiswa
    OUTPUT "Jumlah Lulus: ", jumlahLulus
    OUTPUT "Jumlah Tidak Lulus: ", jumlahTidakLulus

END ALGORITMA


FUNCTION HITUNG_NILAI_AKHIR(kuis, uts, uas, rataTugas)

    nilai <- (0.35 * kuis) +
             (0.15 * uts) +
             (0.30 * uas) +
             (0.20 * rataTugas)

    RETURN nilai

END FUNCTION

