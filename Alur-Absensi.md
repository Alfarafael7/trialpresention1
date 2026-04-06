Flowchart Sistem Absensi Pelatih

Berikut adalah visualisasi alur kerja (workflow) dari sistem absensi khusus pelatih, dari mulai membuka web hingga data tersimpan di database.

graph TD
    graph TD
    A([Mulai]) --> B[Pelatih membuka halaman web absensi]
    B --> C{Apakah pelatih memasukkan PIN?}
    
    C -- Belum --> B
    C -- Ya --> D[Sistem menerima input PIN]
    
    D --> E[(Database SQLite)]
    E --> F{Apakah PIN terdaftar?}
    
    F -- Tidak --> G[Tampilkan Error: PIN Salah]
    G --> B
    
    F -- Ya --> H[Tampilkan Nama Pelatih & Tombol]
    
    H --> I{Pilih Tombol}
    I -- Masuk --> J[Catat Waktu Masuk]
    I -- Keluar --> K[Catat Waktu Keluar]
    
    J --> L[(Database Riwayat)]
    K --> L
    
    L --> M[Tampilkan Pesan Berhasil]
    M --> N([Selesai])

    %% Styling Colors
    classDef startend fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef process fill:#cce5ff,stroke:#007bff,stroke-width:2px;
    classDef decision fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef database fill:#e2e3e5,stroke:#6c757d,stroke-width:2px;
    classDef error fill:#f8d7da,stroke:#dc3545,stroke-width:2px;

    class A,N startend;
    class B,D,H,J,K,M process;
    class C,F,I decision;
    class E,L database;
    class G error;