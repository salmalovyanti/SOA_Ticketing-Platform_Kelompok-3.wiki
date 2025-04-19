## Database `ticketing_platform`

### Rancangan Database ERD Mapping

![image](https://github.com/user-attachments/assets/4d87b197-8bdf-48e1-bc16-2d8736515131)

### Relasi ERD Sistem Ticketing

1. **User <—> Order**
   - **Relasi:** One-to-Many  
   - **Implementasi fitur:** History pembelian, riwayat transaksi user
   - **Penjelasan:** Satu user dapat memiliki banyak order. Setiap order hanya dimiliki oleh satu user.

2. **Order <—> Order_Detail** 
   - **Relasi:** One-to-Many  
   - **Implementasi fitur:** Rincian tiket dalam satu transaksi, invoice detail
   - **Penjelasan:** Satu order dapat memiliki banyak order detail (misalnya membeli 3 tiket sekaligus). Order detail menyimpan informasi seperti tiket apa yang dibeli, harga, dan jumlah.

3. **Order_Detail <—> Ticket**  
   - **Relasi:** Many-to-One  
   - **Implementasi fitur:** Informasi harga, tipe tiket, jumlah pembelian
   - **Penjelasan:** Setiap order detail mengacu pada satu jenis tiket tertentu. Namun, satu tiket bisa dibeli oleh banyak orang (melalui banyak order detail).

4. **Event <—> Ticket**  
   - **Relasi:** One-to-Many  
   - **Implementasi fitur:** Manajemen tiket per event, seperti VIP, Regular, Early Bird
   - **Penjelasan:** Satu event memiliki banyak jenis tiket (VIP, Regular, Early Bird, dll).

5. **Category <—> Event**  
   - **Relasi:** One-to-Many  
   - **Implementasi fitur:** Filter berdasarkan kategori event seperti konser, seminar, workshop
   - **Penjelasan:** Satu kategori (misalnya: konser, seminar, olahraga) bisa memiliki banyak event.

6. **Location <—> Event**  
   - **Relasi:** One-to-Many  
   - **Implementasi fitur:** Event map, lokasi fisik event
   - **Penjelasan:** Satu lokasi bisa digunakan untuk banyak event.

7. **Venue <—> Event**   
   - **Relasi:** One-to-Many  
   - **Implementasi fitur:** Detail tempat duduk, pemetaan venue dalam event
   - **Penjelasan:** Venue adalah bagian dari lokasi yang lebih spesifik (contoh: gedung A, hall B). Satu venue bisa digunakan untuk beberapa event.

8. **Promo_Code <—> Order**  
   - **Relasi:** One-to-Many atau Many-to-Many (tergantung implementasi)  
   - **Implementasi fitur:** Penggunaan diskon saat checkout, tracking penggunaan promo
   - **Penjelasan:** Satu promo bisa digunakan oleh banyak order. Jika kamu ingin melacak penggunaan promo per user, bisa dibuat tabel pivot user-promo atau order-promo.

9. **User <—> Wishlist <—> Event**  
   - **Relasi:** Many-to-Many  
   - **Implementasi fitur:** Simpan event favorit, notifikasi pengingat event
   - **Penjelasan:** Satu user bisa menyimpan banyak event ke wishlist-nya, dan satu event bisa masuk wishlist banyak user. Dibutuhkan tabel pivot `wishlist`.

10. **User <—> Waiting_Queue <—> Event**  
    - **Relasi:** Many-to-Many  
    - **Implementasi fitur:** Sistem ticket war, antrian pembelian tiket otomatis
    - **Penjelasan:** Satu user bisa mengantri untuk beberapa event, dan satu event bisa memiliki banyak user dalam antrian. Biasanya disimpan sebagai entitas `waiting_queue`.

11. **User <—> Cart <—> Ticket**  
    - **Relasi:** Many-to-Many  
    - **Implementasi fitur:** Keranjang belanja, penyimpanan tiket sebelum checkout
    - **Penjelasan:** Satu user bisa punya banyak item di cart, dan satu jenis tiket bisa masuk ke cart banyak user. Dibutuhkan tabel `cart` sebagai pivot.

12. **User <—> Avatar**  
    - **Relasi:** One-to-One  
    - **Implementasi fitur:** Upload avatar, pengaturan profil pengguna
    - **Penjelasan:** Satu user hanya memiliki satu avatar (foto profil).
