# KAL MUN Web Sitesi

Kadıköy Anadolu Lisesi Model United Nations kulübünün resmi web sitesi.

## GitHub Pages'e Yüklemek için Adım Adım Rehber

### 1. GitHub Hesabı Aç
- https://github.com adresine git
- "Sign up" ile ücretsiz hesap oluştur
- Kulüp adına bir hesap açmanı öneririm: örneğin `kalmun2025`

### 2. Yeni Repository Oluştur
- Sağ üstteki "+" butonuna tıkla → "New repository"
- Repository ismi: `kalmun` (veya tam URL için `kalmun2025.github.io`)
- **Public** seçeneğini işaretle (zorunlu, GitHub Pages ücretsiz sadece public'te çalışır)
- "Create repository" tıkla

### 3. Dosyayı Yükle
- Repository sayfasında "Add file" → "Upload files"
- `index.html` dosyasını sürükle-bırak
- "Commit changes" tıkla

### 4. GitHub Pages'i Aktif Et
- Repository'de "Settings" sekmesine tıkla
- Sol menüde "Pages" bölümüne git
- Source kısmında "Deploy from a branch" seç
- Branch: `main` → `/root` → "Save"
- 1-2 dakika bekle

### 5. Site Adresi
Siteniz şu adreste yayınlanacak:
```
https://KULLANICI_ADI.github.io/REPOSITORY_ADI/
```
Örnek: `https://kalmun2025.github.io/kalmun/`

---

## Özel Domain (İsteğe Bağlı)
Eğer okulunuzun sağladığı bir domain varsa (örn. `mun.kal.k12.tr`), GitHub Pages ücretsiz özel domain desteği sunar. Settings → Pages → Custom domain bölümünden ekleyebilirsiniz.

## Siteyi Güncelleme
`index.html` dosyasında değişiklik yaptıktan sonra GitHub'a tekrar yükleyin (veya düzenleyin), site otomatik olarak güncellenir.

## Kişiselleştirme

Sitede değiştirmen gereken yerler:

| Alan | Kod İçindeki Yer |
|------|----------------|
| Yönetim kurulu isimleri | `board-card` div'leri |
| Komite konuları | `committee-card` div'leri |
| Tarihler | timeline bölümü |
| E-posta adresi | `href="mailto:..."` |
| Instagram | `href="https://instagram.com/..."` |
| İstatistikler | `stat-number` span'leri |

Tüm düzenlemeler için HTML bilgisi gerekmez — sadece metin alanlarını değiştirmek yeterlidir.
