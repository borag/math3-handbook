---
title: Geriye ne kaldı
source: content/F9-forcing/12-forcing-proof-assistant/09-fpax-open.md
source_hash: "0bc15c33"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu ciltteki teoremlerden hangilerini bir makine kontrol etti? @fig:fpax-status bunlardan dokuzu için, 25 Aralık 2026'da bulduğumuz duruma göre cevap veriyor.

::: figure fig:fpax-status {fig=f9-fpax-status width=0.95}
Dokuz teorem ve üç sistem. Dolu nokta, yayını olan bir ispattır. İçi boş daire, herkese açık bir deponun yazarının iddiasıdır ve bu iddiayı kontrol etmedik. Kısa çizgi, hiçbir ispat bulamadığımızı söyler.
:::

::: example ex:fpax-count (Bölümleri saymak)
Dokuz satırın beşinde dolu nokta vardır. Bu satırlar dört bölüme aittir. Bölüm 3'te bu, seçim aksiyomuna $\mathbf{L}$ ile giden yoldur; Isabelle/ZF'de [@paulson2003], Kısım 12.7'deki, programın birleştirmediği iki parça hâlindedir. Bölüm 5 ve 6'da bu, zorlama teoremi ya da onun Boole biçimi, CH'nin sağlanmadığı bir model ve CH'nin bağımsızlığıdır [@han2020; @gunther2024]. Bölüm 11'de bu, Lean 4'te Borel belirlenmişliğidir [@manthe2026]. Diğer dört satır için yayımlanmış hiçbir şey bulamadık: $\mathbf{L}$ içinde GCH, Easton teoremi, Martin aksiyomunun bir modeli ve Scott'ın ölçülebilir kardinaller üzerine teoremi. İnternette ve Archive of Formal Proofs listesinde arama yaptık. Bir arama bir şeyi gözden kaçırabilir.
:::

## Lean 4 için iddialar

Lean 3 artık geliştirilmiyor ve ardılı olan Lean 4'ün söz dizimi farklıdır. Bu yüzden Han ve van Doorn'un ispatının taşınması gerekiyordu. Herkese açık birkaç depo bunu yaptığını söylüyor. Birinin adını verelim [@klatzco2026]. Yazarı, taşımanın bir yapay zekâ programının yardımıyla yaklaşık bir hafta sürdüğünü iddia ediyor. Daha büyük bir depo [@xiang2026] daha fazlasını iddia ediyor: CH'nin sağlandığı sayılabilir bir modelin içindeki $\mathbf{L}$ sınıfı, zorlama teoremi, kardinallerin korunması ve Prikry ile Lévy'nin zorlamaları. $\mathbf{L}$ içinde GCH'yi ve sonlu destekli yinelemeleri gelecekte yapılacak iş olarak anıyor. Bu depolardaki önermeleri 25 Aralık 2026'da okuduk, ama depoları derlemedik. Bu tarihte Mathlib'in kendisinde zorlama, $\mathbf{L}$ sınıfı ve Δ-sistemi lemması yoktur.

Böyle bir iddiayı kontrol etmek için ispatları okumazsınız. Dört soru sorarsınız. Dosya derleniyor mu? Son teorem hangi aksiyomları kullanıyor? ZFC ve CH'nin tanımları söylemeleri gerekeni söylüyor mu? Son satırda teoremin kendisi olan bir varsayım var mı?

## Bu ne işe yarar?

Ne elde ettik?

- *Kesin listeler.* Kısım 12.7'deki 22 örnek, “ve benzeri” sözünü kabul etmeyen bir programdan geldi.
- *Daha iyi ifadeler.* Boş küme için yanlış olan bir tanım aynı gün bulunur.
- *Yöntemlere ikinci bir bakış.* Boole değerleri bugün makalelerde sayılabilir modellerden daha az kullanılıyor. Bir tip denetleyicisi için ise daha kısa yol onlardı.
- *Uzun ispatlara güven.* Yinelemeli zorlama içeren akıl yürütmeler yüz sayfayı doldurabilir. Kontrol edilmiş bir kütüphane en çok orada işe yarardı ve en azını orada bulduk.

Bir tip denetleyicisi hangi teoremin ilginç olduğunu söylemez ve bir ispatı açıklamaz.

Bu konuda çalışmak istiyorsanız önce küçük bir parça alın, örneğin iki kısmi sıralı kümenin çarpımını (Kısım 7.5) ya da sonlu destekli bir yinelemenin ccc özelliğini (Bölüm 9). Her ikisi de az mantık, adlar konusunda ise çok özen ister.

## Değerler nereye götürüyor

Bir $\mathbb{B}$-adı, $\mathbb{B}$ üzerinde değişen bir kümedir. $\mathbb{B} = \operatorname{RO}(X)$ için bu küme $X$ uzayı üzerinde değişir: her açık küme üzerinde elemanlarından bazılarını biliriz. Bir uzayın açık kümeleri üzerinde değişen bir küme bir *demet*tir. F10 cildi demetleri nesneleri olarak alır ve onlarla mantık yapar. Orada değerlerin bir Boole cebiri oluşturması gerekmez.

::: check chk:fpax-open
1. Bir depoda `cohen (h : ¬ Prf ZFC CH) : ¬ Prf ZFC CH` teoremi var ve derleniyor. Bu teorem neyi ispatladı?
2. Bu ciltte, üç sütunun hepsinde kısa çizgi olan teoremlerden hangisini ilk olarak denerdiniz? Ondan önce yazılması gereken iki şey söyleyin.
:::
