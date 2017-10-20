Adalah modul yang memungkinkan user memiliki tambahan properti yang tidak ada di modul `user`. Dengan modul ini, seorang user mungkin memiliki sangat banyak properti tanpa harus alter tabel setiap kali ingin menambah properti baru.

## Konfigurasi

Modul ini membutuhkan tambahan konfigurasi pada level modul atau aplikasi yang menyimpan informasi properti-properti yang ingin ditambahkan ke user. Struktur konfigurasinya sama persis dengan konfigurasi [field form](https://github.com/getphun/form) dengan tambahan properti `format` yang sama persis dengan konfigurasi field [formatter](https://github.com/getphun/formatter).

Contoh di bawah adalah contoh sederhana cara menambahkan properti `avatar` dan `birthday` pada user:

```php
<?php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    'form' => [
        'admin-user-profile' => [
            'avatar' => [
                'type' => 'file',
                'label'=> 'Avatar',
                'rules' => [
                    'file' => 'image/*'
                ]
            ]
        ]
    ],

    'user_property' => [
        'avatar' => [
            'form-position' => 'top-left',
            'type' => 'file',
            'label' => 'Avatar',
            'rules' => [
                'file' => 'image/*'
            ],
            'format' => 'media'
        ],
        'birthday' => [
            'form-position' => 'top-right',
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

Dengan penambahan seperti itu, maka service `user` kini memiliki properti `avatar` dan `birthday`. Properti ini hanya ada jika user sudah pernah mengisinya. Untuk mengaksesnya dari kontroler bisa dengan perintah `$this->user->avatar` dan `$this->user->birthday`.

Jika field yang ditambahkan adalah file uploader, maka field tersebut harus didaftarkan pada form `admin-user-profile`, tapi jika bukan, maka tidak perlu menambahkan form rules. Hal ini karena module uploader tidak mengenal dynamic form.

Properti `form-position` adalah tambahan properti yang akan digunakan oleh module [admin-user](https://github.com/getphun/admin-user) untuk menentukan dimana field form tersebut akan ditempatkan. Nilai yang diterima adalah:

1. left
1. top-lef
1. top-right
1. center
1. bottom-left
1. bottom-right

## Formatter

Module ini membawa formatter yang bertugas mengisi properti user dan memformatnya sesuai dengan konfigurasi seperti di atas. Untuk memformat user, silahkan gunakan library bawaan module seperti contoh di bawah:

```php
<?php

$fetch = false; // true;

// single user
$user = \UserProperty\Libraray\Formatter::format($user, $fetch);

// multiple user
$propaskey = false; // 'id';
$users = \UserProperty\Library\Formatter::formatMany($users, $propaskey, $fetch);
```