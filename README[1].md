# MyProject

Bu proje, bir Django projesinde **Admin Paneli üzerinden yönetilebilen bir "Hakkımızda" (About) bölümü** ve **entegre edilmiş bir Anket (Polls) uygulaması** içermektedir.

## Kurulum

1.  **Sanal Ortam Oluşturma ve Aktifleştirme:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

2.  **Gerekli Paketleri Yükleme:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Veritabanı Göçlerini Uygulama:**
    ```bash
    python manage.py migrate
    ```

4.  **Süper Kullanıcı Oluşturma (Admin Paneli için):**
    ```bash
    python manage.py createsuperuser
    # Kullanıcı adı: admin
    # Şifre: admin (Proje kurulumunda otomatik olarak ayarlanmıştır, ancak güvenlik için değiştirmeniz önerilir.)
    ```

5.  **Geliştirme Sunucusunu Başlatma:**
    ```bash
    python manage.py runserver
    ```

## Kullanım

Proje çalıştıktan sonra aşağıdaki adresleri ziyaret edebilirsiniz:

*   **Admin Paneli:** `http://127.0.0.1:8000/admin/`
    *   Giriş yapın (`admin`/`admin`).
    *   **About Content** bölümünden "Hakkımızda" içeriğini ekleyip düzenleyebilirsiniz. (Sadece bir içerik eklenmesine izin verilmiştir.)
    *   **Questions** bölümünden yeni anketler oluşturabilir ve seçeneklerini ekleyebilirsiniz.

*   **Hakkımızda (About) Sayfası:** `http://127.0.0.1:8000/about/`
    *   Admin panelinde eklediğiniz içerik burada görünecektir.

*   **Anketler (Polls) Sayfası:** `http://127.0.0.1:8000/polls/`
    *   Oluşturduğunuz anketleri görebilir, oy kullanabilir ve sonuçları inceleyebilirsiniz.

## Proje Yapısı

*   `MyProject/`: Ana proje ayarları (settings.py, urls.py)
*   `about/`: Admin panelinden yönetilen "Hakkımızda" uygulaması
*   `polls/`: Entegre edilmiş anket uygulaması
*   `templates/`: Proje genelinde kullanılan temel HTML şablonları
*   `requirements.txt`: Proje bağımlılıkları (Sadece `Django` içerir)
*   `manage.py`: Django yönetim komut dosyası
