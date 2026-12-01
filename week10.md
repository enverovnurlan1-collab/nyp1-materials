# Hafta 10

## Görevler

10. Hafta ders dokümanında yer alan Hata Yönetimi Çalışması için verilen gist linkindeki kodların hata yönetimlerinin yapılması.

def ogrenci_notu_getir(isim):
    notlar = {"Erdem": 90, "Ayşe": 85, "Mehmet": 70}
    try:
        return notlar[isim]
    except KeyError:
        print(f"'{isim}' adlı öğrenci not listesinde bulunamadı.")
        return None


def sayi_al_ve_bol(sayi):
    try:
        bolen = int(sayi)
        sonuc = 100 / bolen
    except ValueError:
        print(f"Hata: '{sayi}' geçerli bir tam sayı değil.")
        return None
    except ZeroDivisionError:
        print("Hata: Sıfıra bölme yapılamaz.")
        return None
    else:
        print(f"Sonuç: 100 / {bolen} = {sonuc}")
        return sonuc

def para_cek(miktar):
    bakiye = 5000
    gunluk_limit = 2000

    try:
        try:
            cekilecek_miktar = int(miktar)
        except ValueError:
            raise ValueError(f"'{miktar}' geçerli bir sayısal tutar değil.")

        if cekilecek_miktar <= 0:
            raise ValueError("Çekilecek miktar 0 veya negatif olamaz.")
        if cekilecek_miktar > bakiye:
            raise ValueError(f"Yetersiz bakiye. Mevcut bakiyeniz: {bakiye} TL.")
        if cekilecek_miktar > gunluk_limit:
            raise ValueError(f"Günlük çekim limitini ({gunluk_limit} TL) aştınız.")

        bakiye -= cekilecek_miktar

    except ValueError as hata:
        print(f"İşlem Başarısız: {hata}")
        return None
    else:
        print(f"{cekilecek_miktar} TL çekildi. Kalan bakiye: {bakiye} TL.")
        return bakiye
    finally:
        print("İşlem sonlandırıldı.")
