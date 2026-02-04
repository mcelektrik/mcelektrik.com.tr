# Firma Özel Fiyat Teklifi Programı (PC Uygulaması)

Bu depo, firmanıza özel fiyat teklifi (proforma/teklif) oluşturma ihtiyaçlarınıza yönelik bir masaüstü (PC) uygulaması planı için başlangıç dokümantasyonu içerir.

## Amaç
- Tekliflerin hızlı, hatasız ve standart bir formatta hazırlanması.
- Müşteri, ürün/hizmet ve fiyatlandırma bilgilerinin tek merkezde yönetilmesi.
- Teklif şablonlarının kurumsal kimliğe uygun şekilde özelleştirilebilmesi.

## Hedef Kullanıcılar
- Satış ekibi
- Operasyon / teklif hazırlama personeli
- Yönetim (raporlama ve onay için)

## MVP (İlk Sürüm) Özellikleri
- **Müşteri Yönetimi**: Müşteri kartları, iletişim bilgileri, adresler.
- **Ürün/Hizmet Kataloğu**: Kalem bazlı fiyatlar, birimler, KDV oranları.
- **Teklif Oluşturma**: Teklif numarası, geçerlilik tarihi, ödeme/teslimat şartları.
- **PDF/Doküman Çıktısı**: Kurumsal şablonla PDF alma.
- **Şablon Yönetimi**: Logo, renkler, imza alanları, banka bilgileri.
- **Versiyonlama**: Teklif revizyonları ve geçmişi.

## Geliştirme Notları (Önerilen Mimari)
- **Uygulama Tipi**: Masaüstü (Windows öncelikli, isteğe bağlı macOS/Linux)
- **Teknoloji Seçenekleri**:
  - Electron + React/Vue
  - .NET (WPF/WinUI)
  - Python (PySide/PyQt)
- **Veritabanı**: SQLite (lokal), ileride opsiyonel merkezi DB (PostgreSQL)
- **Dosya Çıktısı**: PDF üretimi ve teklif arşivi

## Veri Modeli (Özet)
- **Müşteri**: id, ad, vergi_no, adres, email, telefon
- **Ürün/Hizmet**: id, ad, birim, birim_fiyat, kdv_orani
- **Teklif**: id, teklif_no, müşteri_id, tarih, geçerlilik_tarihi, durum
- **TeklifKalem**: id, teklif_id, ürün_id, miktar, birim_fiyat, indirim

## Sonraki Adımlar
1. Net gereksinim analizi (sektör, iş akışı, kullanıcı sayısı).
2. Teklif şablon örnekleri ve çıktı formatı kararı.
3. Teknoloji seçimi ve prototip.
4. MVP geliştirme ve kullanıcı testleri.

## Sormamız Gereken Kritik Sorular
- Teklifler kaç kullanıcı tarafından hazırlanacak?
- Bulut senkronizasyonu gerekiyor mu?
- Mevcut ERP/CRM entegrasyonu var mı?
- Onay süreci/iş akışı ihtiyacı var mı?
- Çoklu para birimi ve kur desteği gerekli mi?

---
Bu dosya, proje kapsamını netleştirmek için başlangıç noktasıdır. İsterseniz ihtiyaçlarınıza göre detaylandırabiliriz.
