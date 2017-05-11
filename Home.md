Adalah modul yang memungkinkan user memiliki tambahan properti yang tidak ada di modul `user`. Dengan modul ini, seorang user mungkin memiliki sangat banyak properti tanpa harus alter tabel setiap kali ingin menambah properti user baru.

## Struktur Tabel

Tabel `user_property` dipartisi menjadi 50 dengan property key `user`. Yang artinya, proses dengan tabel akan lebih cepat jika dalam where query ada selector `user`.

## Konfigurasi

Modul ini membutuhkan tambahan konfigurasi pada level modul atau aplikasi yang menyimpan informasi properti-properti yang ingin ditambahkan ke user. Struktur konfigurasinya sama persis dengan konfigurasi [field form](https://github.com/getphun/form) dengan tambahan properti `format` yang sama persis dengan konfigurasi field [formatter](https://github.com/getphun/formatter).

Contoh di bawah adalah contoh sederhana cara menambahkan properti `avatar` dan `birthday` pada user:

```php
<?php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    'user_property' => [
        'avatar' => [
            'type' => 'image',
            'label' => 'Avatar',
            'rules' => [
                'file' => 'image/*'
            ],
            'format' => 'media'
        ],
        'birthday' => [
            'type'  => 'date',
            'label' => 'Birthday',
            'rules' => [
                'date' => 'Y-m-d'
            ],
            'format' => 'date'
        ]
    ]
];
```

Dengan penambahan seperti itu, maka service `user` kini mungkin memiliki properti `avatar` dan `birthday`. Properti ini hanya ada jika user sudah pernah mengisinya. Untuk mengaksesnya dari kontroler bisa dengan perintah `$this->user->avatar` dan `$this->user->birthday`.