1. What are the key differences between unary, server streaming, and bi-directional streaming RPC methods, and in what scenarios would each be most suitable?
= Unary untuk 1 request/response (API biasa). Server streaming mengirim aliran data (notifikasi). Bidirectional untuk chat real-time.

2. What are the potential security considerations involved in implementing a gRPC service in Rust, particularly regarding authentication, authorization, and data encryption?
= Butuh enkripsi TLS untuk jalur komunikasi, serta penggunaan interceptor untuk validasi token (JWT) dan manajemen hak akses user.

3. What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?
= Mengelola state koneksi konkuren, mencegah dead-lock sinkronisasi thread, dan menangani pemutusan koneksi klien tiba-tiba.

4. What are the advantages and disadvantages of using the tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?
= Unggul karena memudahkan integrasi channel mpsc Tokio. Lemahnya ada overhead memori dan resiko antrean jika aliran lambat dikonsumsi.

5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity, promoting maintainability and extensibility over time?
= Strukturkan dengan memisah definisi protobuf, logika inti bisnis, dan handler gRPC ke file terpisah. Gunakan trait untuk abstraksi.

6. In the MyPaymentService implementation, what additional steps might be necessary to handle more complex payment processing logic?
= Diperlukan validasi data ketat, interaksi gateway eksternal, mekanisme pengulangan gagal (retry), dan pencatatan riwayat ke database.

7. What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems, particularly in terms of interoperability with other technologies and platforms?
= Membentuk arsitektur microservice cepat dengan kontrak kuat. Lintas bahasa mudah, tapi butuh proxy tambahan untuk klien web browser.

8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?
= HTTP/2 efisien berkat multiplexing dan kompresi header biner. Kekurangannya adalah proses debugging manual lebih sulit dibanding teks.

9. How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?
= REST memaksa klien melakukan polling yang berat di jaringan. gRPC bidirectional menahan satu koneksi ringan untuk data instan dua arah.

10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?
= Protobuf memaksa tipe data pasti dan ukuran biner super kecil. Ini sangat cepat diproses, namun tidak sefleksibel JSON jika skema berubah.