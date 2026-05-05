# Smart Community Service System

Backend REST API Spring Boot untuk Sistem Peningkatan Pelayanan Masyarakat.

## Teknologi
- Java 17+
- Spring Boot 4.0.6
- Spring Web
- Spring Data JPA
- MySQL

## Cara Menjalankan
1. Buat database MySQL bernama `smart_community_db`, atau biarkan `createDatabaseIfNotExist=true` membuat otomatis.
2. Sesuaikan username/password di `src/main/resources/application.properties`.
3. Jalankan:

```bash
mvn spring-boot:run
```

Aplikasi berjalan di:

```text
http://localhost:8080
```

## Contoh JSON

### POST /users
```json
{
  "nama": "Budi",
  "email": "budi@email.com",
  "password": "12345",
  "role": "CITIZEN"
}
```

### POST /services
```json
{
  "namaLayanan": "Surat Domisili",
  "deskripsi": "Layanan pembuatan surat domisili",
  "persyaratan": "KTP, KK",
  "estimasiWaktu": "2 hari"
}
```

### POST /complaints
```json
{
  "userId": 1,
  "judul": "Lampu Jalan Mati",
  "isiPengaduan": "Lampu jalan di RT 02 mati sejak kemarin."
}
```

### POST /service-requests
```json
{
  "userId": 1,
  "serviceId": 1,
  "catatanAdmin": "Menunggu verifikasi dokumen"
}
```
