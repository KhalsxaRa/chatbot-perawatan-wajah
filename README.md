# Asisten Perawatan Wajah - Kecerdasan Buatan kelas B
Ini merupakan aplikasi chatbot untuk membantu pelanggan mendapatkan informasi tentang perawatan kulit, seperti IPL, Salmon DNA, Derma Pen, dan PRP dari segi manfaaat durasi dan proses pemulihan pada masing-masing perawatan kulit

Project ini dibuat untuk:
- membantu pengguna bertanya tentang treatment kulit
- memberikan informasi yang relevan dan mudah dipahami
- mempermudah akses informasi tanpa harus datang langsung ke klinik
- menunjukkan penggunaan AI dalam aplikasi berbasis chatbot

## Siapa yang bisa menggunakan aplikasi ini?

Aplikasi ini dapat digunakan oleh:
- pelanggan yang ingin mengetahui jenis treatment kulit
- tim klinik yang ingin menjelaskan produk atau layanan
- developer yang ingin melihat cara kerja chatbot berbasis AI

## Fitur Utama

- Chatbot berbasis teks
- Menjawab pertanyaan tentang IPL
- Menjawab pertanyaan tentang Salmon DNA
- Menjawab pertanyaan tentang Derma Pen
- Menjawab pertanyaan tentang PRP
- Memberikan informasi tentang manfaat, durasi, dan waktu pemulihan
- Antarmuka sederhana menggunakan Gradio
- Integrasi dengan Gemini AI untuk jawaban yang lebih fleksibel

## Cara Kerja Aplikasi

Aplikasi bekerja dengan cara berikut:
1. Pengguna mengirim pertanyaan melalui chat
2. Sistem memeriksa apakah pertanyaan termasuk kategori treatment tertentu
3. Jika pertanyaan relevan, chatbot akan memberikan jawaban berdasarkan data yang sudah disiapkan
4. Jika pertanyaan tidak sesuai dengan pola yang sudah ditentukan dan diluar konteks, chatbot akan menggunakan jawaban  sesuai kondisi di atas seperti : maaf, saya tidak mengenali treatment yang Anda maksud.
5. Jawaban diberikan dalam bahasa yang sederhana dan profesional

## Teknologi yang Digunakan

- Python
- Gradio
- Google Generative AI (Gemini)
- dotenv
- Regular Expression (regex)

## Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat Anda sudah memiliki:
- Python 3.9 atau versi lebih baru
- Internet aktif
- Kunci API Google Gemini

## Langkah Instalasi

1. Clone atau unduh project ini
2. Buka terminal di folder project
3. Instal dependency yang dibutuhkan

```bash
pip install python-dotenv gradio google-generativeai

