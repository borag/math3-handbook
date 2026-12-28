---
title: Başarısız olan şifreler
source: content/C9-cryptography/01-security-definitions/01-secd-opening.md
source_hash: "6c668be8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mesajda TLLA TL HA AOL NHAL yazıyor. Mesajın İngilizce olduğunu ve her harfin alfabede aynı sayıda yer ileri kaydırıldığını biliyorsunuz. Olası 26 kaydırmayı elle deneyin; bunlardan biri MEET ME AT THE GATE verir. Bu, kaydırma şifresidir. Anahtarı yer sayısıdır, burada 7'dir ve bütün anahtarları deneyen bir saldırgan kazanır.

::: definition def:secd-cipher (Simetrik şifre)
$\mathcal{K}$, $\mathcal{M}$ ve $\mathcal{Y}$ sırasıyla anahtarların, mesajların ve şifreli metinlerin sonlu kümeleri olsun. Şu üç algoritmadan oluşan $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ üçlüsüne **simetrik şifre** (symmetric cipher) denir.

- $\mathrm{Gen}$, her anahtara pozitif bir olasılık veren sabit bir dağılıma göre bir $k \in \mathcal{K}$ anahtarı çeker.
- $\mathrm{Enc}$, bir $k$ anahtarı ile bir $m$ mesajı alır ve bir $\mathrm{Enc}(k, m) \in \mathcal{Y}$ şifreli metni döndürür. Kendine ait rastgele seçimler kullanabilir.
- $\mathrm{Dec}$, bir anahtar ile bir şifreli metin alır ve hiçbir rastgele seçim yapmadan bir mesaj döndürür.

Şifre doğrudur: her $k$, her $m$ ve $\mathrm{Enc}$ algoritmasının seçimlerinin her sonucu için $\mathrm{Dec}(k, \mathrm{Enc}(k, m)) = m$ olur.
:::

Simetrik sözcüğü, iki tarafın da aynı anahtarı taşıdığını söyler. Bölüm 5'e kadar her şifre simetriktir ve kısaca şifre deriz. $\mathrm{Gen}$ ile çekilen bir anahtar için $k \leftarrow \mathrm{Gen}$, sonlu bir $S$ kümesinden düzgün bir seçim için $x \leftarrow S$ yazarız.

A'dan Z'ye harfleri 0 ile 25 arasındaki sayılar olarak yazın. Kaydırma şifresinde $\mathcal{K} = \mathbb{Z}/26$ olur ve her harfe $k$ eklenir. Yerine koyma şifresi, anahtar olarak 26 harfin bir $\pi$ permütasyonunu alır ve her $x$ harfinin yerine $\pi(x)$ koyar. Bu şifrenin $26! = 403\,291\,461\,126\,605\,635\,584\,000\,000$ anahtarı vardır ve $\log_2 26! = 88.38$ olur. Hepsini denemek, saniyede $10^{18}$ anahtarla 12.8 yıl sürer.

::: example ex:secd-substitution (Harf sayımlarıyla kırılan bir yerine koyma şifresi)
@fig:secd-letters içindeki (a) panelinin metni Lizbon'daki bir tüccarı anlatır ve 541 harflidir. Şifreli metni `QDTKEIQFZOFSOLWGFVKGZTZGIOLWKG` ile başlar. Saldırgan yalnızca şifreli metni görür. T harfi 60 kez, Q 54 kez, G 45 kez, I 44 kez geçer. İngilizcede en sık geçen harf e'dir, bu yüzden T büyük olasılıkla e'nin yerine geçer. Sonra üç harfli grupları sayın. ZIT grubu 12 kez geçer ve başka hiçbir grup 7 kezden fazla geçmez. İngilizcenin en sık geçen kelimesi “the” kelimesidir, e ile biter ve ZIT de T ile biter. Demek ki Z, t'nin; I da h'nin yerine geçer.

Gerisi bir bulmacadır. Başlangıç artık `??e??h??t` diye okunur ve hemen ardından gelen `tet?h?????the?`, “to his brother” kelimelerini akla getirir. Tam kelimeler daha çok harf verir, böylece anahtarı da verir. Saldırı hiçbir zaman bir anahtar denemez.
:::

Harf sayımlarının ne kadar dengesiz olduğunu tek bir sayı ölçer. Bir $s$ metninin $n \ge 2$ harfi olsun ve $j$ harfi bu metinde $n_j$ kez geçsin. $s$ metninin rastgele seçilen iki farklı yerinde aynı harfin bulunması olasılığına bu metnin **çakışma indeksi** (index of coincidence) denir:
$$ I(s) = \sum_{j=0}^{25} \frac{n_j (n_j - 1)}{n(n - 1)} . $$ {#eq:secd-coincidence}
Bir yerine koyma, $n_j$ sayılarının yerlerini değiştirir, bu yüzden $I$ değerini değiştirmez. Dağılımı $(p_j)$ olan $n$ bağımsız harf için her yer çifti $\sum_j p_j^2$ olasılıkla uyuşur, bu yüzden bu toplam $I$ için beklenen değerdir. İngilizcenin harf sıklıkları [@lewand2000] $\sum_j p_j^2 = 0.0655$ verir. Düzgün dağılımlı harfler $1/26 = 0.0385$ verir. Örnekteki metin için $I = 0.0644$ olur, şifreli metni için de aynıdır.

Vigenère şifresi sayımları gizlemeye çalışır. Anahtarı $t$ harfli bir kelimedir. Anahtarın harflerini mesajın harflerine 26 modunda ekler ve anahtar bitince onu yeniden başlatır. PRIME anahtarıyla metnimizin indeksi $0.0441$ değerine düşer. Ama $i, i + 5, i + 10, \ldots$ yerlerindeki harflerin hepsi aynı anahtar harfiyle kaydırılmıştır, bu yüzden böyle her sütun bir kaydırma şifresidir ve İngilizcenin indeksini korur.

::: algorithm alg:secd-coincidence (Bir Vigenère metninin periyodu)
1. girdi: bir $s$ şifreli metni, $s$ metninin uzunluğunun en çok yarısı olan bir en büyük periyot $D$ ve $0.0385$ ile $0.0655$ arasında bir $\beta$ sınırı
2. $d = 1, 2, \ldots, D$ için:
3. $\quad$ $s$ metnini $d$ sütuna ayırın; burada $i$ sütunu $i, i + d, i + 2d, \ldots$ yerlerindeki harfleri tutar
4. $\quad$ her sütunun @eq:secd-coincidence ile verilen çakışma indeksini ve bu $d$ sayının $\mu_d$ ortalamasını hesaplayın
5. $\quad$ $\mu_d \ge \beta$ ise $d$ değerini döndürün
6. periyot yok sonucunu döndürün
:::

@fig:secd-vigenere içinde 5, 10 ve 15 periyotları göze çarpar; $\mu_5 = 0.0664$ olur. Diğer bütün ortalamalar $0.048$ değerinin altındadır. $\beta = 0.055$ ile algoritma 5 döndürür. O zaman her sütun yalnızca 26 anahtarı olan bir kaydırma şifresidir ve harf sayımları İngilizceye en iyi uyan kaydırma, anahtarın bir harfini verir. Metnimiz için beş sütun PRIME kelimesini oluşturur. Yöntem sezgiseldir: sayımların oturmasına yetecek kadar uzun sütunlar gerektirir.

::: figure fig:secd-vigenere {fig=c9-secd-vigenere width=0.86}
PRIME anahtarlı Vigenère şifresi altındaki 541 harfli metin için, sütunların ortalama çakışma indeksinin tahmin edilen $d$ periyoduna göre değişimi. Kesikli çizgiler İngilizcenin ve düzgün dağılımlı harflerin değerleridir. Gerçek periyot olan 5'in katları üst çizgiye ulaşır.
:::

`games` paketi indeksi aşağıdaki gibi hesaplar. `MeanCoincidence` ve `Period` fonksiyonları algoritmayı yürütür.

```go file=examples/C9/games/games.go region=coincidence
// Coincidence returns the index of coincidence of s: the probability
// that two different places of s hold the same letter.
func Coincidence(s string) float64 {
    pairs := 0
    for _, n := range Counts(s) {
        pairs += n * (n - 1)
    }
    return float64(pairs) / float64(len(s)*(len(s)-1))
}
```

Bu saldırıların her biri şifrenin çalışma biçimini kullandı ve yalnızca anahtar bilinmiyordu. Tüccar yöntemi de gizli tutabilir miydi? Bir yöntem makinelerin içine yerleştirilir ve memurlara öğretilir. Dışarı sızar ve kimse onu bir anahtar kadar hızlı değiştiremez. Kerckhoffs 1883'te, bir sistemin düşmanın eline geçtiğinde de güvenli kalmasını istedi [@kerckhoffs1883].

::: definition def:secd-kerckhoffs (Kerckhoffs ilkesi)
Bir güvenlik iddiası, iddia edilen sınıftan olup üç algoritmayı ve anahtarın dağılımını bilen her saldırgana karşı geçerli olduğunda **Kerckhoffs ilkesi**ne (Kerckhoffs's principle) uyar. Saldırgan, çekilen anahtarı bilmez; $\mathrm{Gen}$ ve $\mathrm{Enc}$ algoritmalarının rastgele seçimlerini de bilmez.
:::

Bu kitabın her tanımı bu ilkeye uyar. İlke savunana da yardım eder: herkese açık bir yöntemi herkes test edebilir. Bu kitabın programları yalnızca çalışma amaçlıdır. Gerçek programlar, Go'nun `crypto` paketleri gibi test edilmiş bir kütüphaneyi çağırır.

::: pitfall pit:secd-key-count (Çok anahtar var, güvenlik yok)
Küçük bir anahtar kümesi bir şifreyi zayıf yapar, ama büyük bir küme onu güçlü yapmaz. Anahtar sayısı yalnızca bir saldırıyı sınırlar ve saldırıyı saldırgan seçer.
:::

::: check chk:secd-opening
1. Anahtarı 5 harfli olan Vigenère şifresinin kaç anahtarı vardır ve @alg:secd-coincidence algoritmasını kullanan saldırgan bunların yerine kaç kaydırma şifresi çözer?
2. BANANA metni bir yerine koyma şifresiyle şifreleniyor. Şifreli metnin çakışma indeksi nedir?
3. Bir şirket, anahtarı olmayan gizli bir yöntem satıyor. Bu yöntem @def:secd-cipher anlamında bir şifre midir ve bir müşteri programı okuduğunda ne olur?
:::
