---
title: Alıştırmalar
source: content/C9-cryptography/04-hash-functions/exercises.md
source_hash: "319bb7e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hmsg-poly-compute {level=1}
$\mathbb{F}_{1019}$ üzerinde @ex:hmsg-poly-code içindeki polinom kodunu, $k = 345$ noktası ve $r = 712$ maskesiyle alın.

1. $m = (1, 2, 3)$'ün etiketini Horner kuralıyla hesaplayın. Her adımı yazın.
2. $(3, 141, 0)$ ve $(0, 3, 141)$ mesajlarının etiketlerini hesaplayın ve $(3, 141)$'in $886$ etiketiyle karşılaştırın.
3. Uzunluk bloğunu atın; bir $(m_1, \ldots, m_s)$ mesajı $m_1 x^s + \cdots + m_s x$ polinomunu versin. O zaman 2. maddedeki üç mesajdan hangilerinin polinomu aynıdır?
:::

::: exercise exr:hmsg-proof-size {level=1}
Bir sunucu, @def:hmsg-merkle-tree içindeki gibi, $n = 2^{16}$ kaydı SHA-256 kullanan bir Merkle ağacında tutuyor.

1. Bir ispatın kaç değeri vardır, ispat kaç bayttır?
2. İstemci bir ispatı kontrol etmek için SHA-256'yı kaç kez çağırır, sunucu ağacı kurmak için kaç kez çağırır?
3. Sunucu, $2^{17}$ kayıt olana kadar kayıt ekliyor. 1 ve 2. maddelerin cevapları nasıl değişir?
:::

::: exercise exr:hmsg-birthday-160 {level=1}
SHA-1'in çıktıları 160 bittir.

1. @prop:hmsg-birthday-attack sonrasındaki sayıları kullanarak, 160 bitlik rastgele bir fonksiyona yapılan doğum günü saldırısının ortalama hesaplama sayısını ve saldırının kaç hesaplamadan sonra $1/2$ olasılıkla başarılı olduğunu bulun.
2. Bir makine her saniye $2^{40}$ değer hesaplıyor. 1. maddedeki sayı için yaklaşık kaç yıl gerekir?
3. SHA-1'in Kısım 4.5'teki çakışması, sıkıştırma fonksiyonunun yaklaşık $2^{63.1}$ çağrısını gerektirdi. Hızı, doğum günü saldırısının hızının kaç katıydı?
:::

::: exercise exr:hmsg-cbc-fails {level=2}
$E$, $n$ bitlik bloklar üzerinde bir blok şifre olsun ve $\mathrm{CBC}_k$, herhangi sayıda blokluk mesajlar üzerinde @eq:hmsg-cbc-mac ile verilen zincir olsun.

1. Tek blokluk tek bir mesajın etiketini soran ve sonra iki blokluk bir mesajın etiketini taklit eden bir saldırgan verin.
2. Saldırgan, $m = (m_1, \ldots, m_s)$ ve $m' = (m'_1, \ldots, m'_r)$ mesajlarının $t$ ve $t'$ etiketlerini biliyor. Etiketi $t'$ olan $s + r$ blokluk bir mesaj bulun.
3. Onarılmış bir kod, blok sayısını tutan bir blok ekler: $m = (m_1, \ldots, m_s)$'nin etiketi $\mathrm{CBC}_k(m_1, \ldots, m_s, \langle s \rangle)$'dir; burada $\langle s \rangle$, $s$ sayısının bloğudur. Üç etiket soran ve sonra bir etiketi taklit eden bir saldırgan verin. İpucu: tek blokluk iki mesajın etiketini, sonra da ikinci bloğu $\langle 1 \rangle$ olan üç blokluk bir mesajın etiketini sorun.
:::

::: exercise exr:hmsg-nonce-reuse {level=2}
@prop:hmsg-nonce-reuse önermesini ispatlayın. Önce $D$'nin, derecesi en çok $l$ olan ve $D(k) = 0$ eşitliğini sağlayan sıfırdan farklı bir polinom olduğunu gösterin. Sonra saldırgan $D$'nin bir $x$ kökünü düzgün dağılımla seçsin; $x = k$ olduğunda maske tahmininin ve taklit etiketinin doğru olduğunu gösterin. İki etiket verildiğinde $k$'nin dağılımı ne olursa olsun, bu olayın olasılığı neden en az $1/l$'dir?
:::

::: exercise exr:hmsg-length-extension {level=2}
`examples/C9/hashing` paketinde, SHA-256 zincirinin bir adımını sekiz kelimelik bir zincir değeri üzerinde yürüten `Compress` fonksiyonu vardır. Ayrıca $n$ baytlık bir metnin dolgusunu döndüren `Pad` fonksiyonu vardır.

1. Bir $t = \mathrm{SHA256}(x)$ değerini, $x$'in bayt cinsinden $n$ uzunluğunu ve bir $y$ kelimesini alan ve $x$'i kullanmadan $\mathrm{SHA256}(x \,\|\, \mathrm{Pad}(n) \,\|\, y)$ değerini döndüren bir fonksiyon yazın. @prop:hmsg-length-extension ispatını izleyin.
2. Fonksiyonunuzu bildiğiniz bir anahtarla test edin. $k$, $\texttt{00}, \texttt{01}, \ldots, \texttt{0f}$ 16 baytı ve $m$, `colour=red` metni olmak üzere $x = k \,\|\, m$ olsun; $y$ ise `&colour=blue` metni olsun. Fonksiyonunuzun sonucunu bütün kelimenin `Sum256` değeriyle karşılaştırın.
3. Aynı fonksiyon, 512 bitlik bir zincir değerinin 256 bitini veren SHA-512/256 için neden başarısız olur?
:::

::: exercise exr:hmsg-mac-then-encrypt {level=2}
CBC kipiyle önce etiketle sonra şifrele yönteminde gönderen, $m$'nin sonuna $\mathrm{Mac}_{k_M}(m)$ etiketini ekler, sonuca Bölüm 3'teki gibi, değeri $p$ olan $p$ baytla dolgu ekler ve onu şifreler. Alıcı şifreyi çözer, dolguyu kontrol eder, onu çıkarır ve sonra etiketi kontrol eder.

1. Alıcı, yanlış bir dolguyu ve yanlış bir etiketi iki farklı hata olarak bildiriyor. Bölüm 3'teki dolgu kâhini saldırısının herhangi bir şifreli metni çözdüğünü gösterin. Etiket onu neden durdurmaz?
2. Alıcı şimdi iki durumda da aynı $\bot$'u döndürüyor, ama etiketi yalnızca dolgu doğru olduğunda hesaplıyor. Saldırgan hâlâ neyi ölçebilir?
3. Önce şifrele sonra etiketle yönteminde neden bu sorun yoktur?
:::

::: exercise exr:hmsg-half-input {level=2}
$(\mathrm{Gen}, H)$, çıktıları $\ell$ bitlik, çakışmaya dirençli bir özet fonksiyonu olsun.

1. $H'^s(x) = b \,\|\, H^s(x)$ olsun; burada $b$, $x$'in ilk bitidir ve boş kelime için $b = 0$'dır. $H'$'nün çakışmaya dirençli olduğunu gösterin.
2. Tam olarak $2\ell$ bitlik girdiler üzerinde $G^s(x) = u \,\|\, H^s(x)$ olsun; burada $u$, $x$'in ilk yarısıdır. $G$'nin bu girdiler üzerinde çakışmaya dirençli olduğunu gösterin.
3. $2\ell$ bitlik gizli bir $x$'ten $G^s(x)$ olarak bir anahtar türetiliyor. Anahtar $x$'in ne kadarını gösterir? Bu, çakışma direnci ve gizlilik hakkında ne söyler?
:::

::: exercise exr:hmsg-strong {level=2}
$(\mathrm{Mac}, \mathrm{Vrfy})$, olağan doğrulamalı, varoluşsal olarak taklit edilemez bir kod olsun. Yeni bir kod her etikete düzgün dağılımlı bir $\beta$ biti ekler, $\mathrm{Mac}'_k(m) = \mathrm{Mac}_k(m) \,\|\, \beta$, ve doğrulaması etiketin son bitini yok sayar.

1. Yeni kodun varoluşsal olarak taklit edilemez olduğunu gösterin. Ona karşı bir taklitçiyi eski koda karşı bir taklitçiye dönüştürün.
2. Onun güçlü biçimde taklit edilemez olmadığını gösterin.
:::

::: exercise exr:hmsg-encrypt-and-mac {level=2}
Şifrele ve etiketle yönteminde gönderen $\mathrm{Enc}(k_E, m)$ ve $\mathrm{Mac}_{k_M}(m)$ gönderir.

1. Kod, HMAC gibi, deterministik ve varoluşsal olarak taklit edilemez olsun. Seçilmiş açık metinli oyunda, şifre ne olursa olsun, avantajı $\frac12$ eksi ihmal edilebilir bir miktar olan bir saldırgan verin.
2. $(\mathrm{Mac}, \mathrm{Vrfy})$ varoluşsal olarak taklit edilemez bir kod olsun. $b$, $m$'nin ilk biti olmak üzere $\mathrm{Mac}'_k(m) = b \,\|\, \mathrm{Mac}_k(m)$'nin de varoluşsal olarak taklit edilemez olduğunu gösterin. Bu kodla şifrele ve etiketle yöntemi, hattı dinleyen birine ne gösterir?
:::

::: exercise exr:hmsg-compute {level=2 compute=true}
`examples/C9/hashing` paketinin `Prefix32` fonksiyonu, bir sayının ondalık yazılışının SHA-256 değerinin ilk 32 bitini döndürür. `0`, `1`, `2` ve devamı olan kelimelerin özetini alın, değerlerin bir tablosunu tutun ve ikinci kez gelen ilk değerde durun. Bu değeri hangi iki sayı verir ve ortak değer nedir? Sonunda tabloda kaç kayıt vardır? $N = 2^{32}$ için @prop:hmsg-birthday-attack içindeki ortalamayla karşılaştırın.
:::

::: exercise exr:hmsg-lean {level=2 lean=true}
9 bitlik kelimelerden 8 bitlik kelimelere giden bir özetin, güvercin yuvası ilkesi gereğince, bir çakışması olmalıdır. Lean'de $n$ bitlik bir kelime, `Fin n`'den `Bool`'a bir fonksiyondur. İddiayı `Fintype.exists_ne_map_eq_of_card_lt` ile ispatlayın.

```lean
example (f : (Fin 9 → Bool) → (Fin 8 → Bool)) :
    ∃ x y, x ≠ y ∧ f x = f y := by
  sorry
```
:::

::: exercise exr:hmsg-suffix-free {level=3}
@def:hmsg-merkle-damgard içinde sıfır bitlerinin ve uzunluk bloğunun yerine, her $x$ girdisini tam bloklardan oluşan dolgulu bir $\mathrm{pad}(x)$ kelimesine dönüştüren herhangi bir kural koyun. $x \ne x'$ için $\mathrm{pad}(x)$ blok kelimesi, eşitlik de dâhil olmak üzere, hiçbir zaman $\mathrm{pad}(x')$'nün son parçası değilse kurala soneksiz deyin.

1. @thm:hmsg-merkle-damgard teoremini her soneksiz kural için ispatlayın.
2. SHA-256'nın dolgusunun soneksiz olduğunu gösterin.
3. Kural yalnızca 1 bitini ve tam bir bloğa kadar sıfır bitlerini eklesin. Soneksiz olmadığını gösterin ve $h^s(\mathrm{IV} \,\|\, u) = \mathrm{IV}$ olan bir $u$ bloğu için @eq:hmsg-chain zincirinin çakışmasını verin.
:::

::: exercise exr:hmsg-multicollision {level=3}
Bir 3-çakışma, aynı değeri alan üç farklı girdinin kümesidir. $y_1, \ldots, y_n$ bağımsız olsun ve $N$ elemanlı bir küme üzerinde düzgün dağılsın.

1. Bunlardan üçünün eşit olması olasılığının en çok $\binom{n}{3} / N^2$ olduğunu gösterin.
2. $N = 2^{32}$ için eşit üçlülerin sayısının beklenen değerinin 1 olduğu $n$'yi bulun. Bunu doğum günü saldırısıyla karşılaştırın.
3. Madde 1'i $r$ eşit değere genelleştirin ve $\ell$ bitlik rastgele bir fonksiyonun bir $r$-çakışması için yaklaşık $2^{(r-1)\ell/r}$ hesaplama gerektiği sonucuna varın.
:::

::: exercise exr:hmsg-tree-domains {level=3}
Bir doğrulayıcı, bir $r$ kökü için herhangi uzunluktaki ispatları kabul ediyor: $D$'yi ispatın uzunluğuna eşit alarak @alg:hmsg-merkle-tree algoritmasını çalıştırıyor. Dürüst ağacın derinliği $D$, kökü $r$'dir.

1. Bir saldırgan bir $i$ indisi, bir $d$ kelimesi ve doğrulayıcının kabul ettiği, uzunluğu $D' \ne D$ olan bir ispat veriyor. Bu verilerden ve dürüst ağaçtan $H^s$'nin bir çakışmasının çıktığını gösterin. İpucu: iki yol boyunca kökten aşağı yürüyün ve kısa olan yolun bittiği yerde girdilerin ilk baytına bakın.
2. $\mathtt{00}$ ve $\mathtt{01}$ baytlarını atın. @pit:hmsg-leaf-node içindeki saldırının $D - 1$ uzunluklu, kabul edilen bir ispat verdiğini ve bundan bir çakışma çıkmadığını gösterin.
3. @pit:hmsg-domains ile karşılaştırın. İki bayt hangi iki rastgele kâhini birbirinden ayrı tutar?
:::

::: exercise exr:hmsg-hash-then-prf {level=3}
$(\mathrm{Gen}, H)$, çıktıları $\ell$ bitlik ve çakışmaya dirençli, $F$ ise $\ell$ bitlik girdiler üzerinde, çıktıları $\ell'$ bitlik bir sözde rastgele fonksiyon olsun. Kod önce özet alır: $\mathrm{Mac}_k(m) = F_k(H^s(m))$; burada $s$ bir kez çekilir ve herkese açıklanır.

1. Bu kodun varoluşsal olarak taklit edilemez olduğunu ispatlayın. $H^s(m^*)$'ın bir $m_i$ sorgusu için $H^s(m_i)$'ye eşit olması olayına göre ayırın ve diğer durum için @thm:hmsg-prf-mac teoremini kullanın.
2. Sınırı @eq:hmsg-prf-mac biçiminde yazın.
3. Bir saldırgan $H^s$'nin bir $m \ne m'$ çakışmasını biliyor. Tek bir sorguyla bir etiketi taklit edin. HMAC neden çakışma direncinin yalnızca zayıf bir biçimini, bu kod ise tam biçimini gerektirir?
:::

::: exercise exr:hmsg-joux {level=4 source=joux2004b}
$H$, zincir değerleri $n$ bitlik bir $h$ sıkıştırma fonksiyonundan elde edilen bir Merkle-Damgård fonksiyonu olsun.

1. $h$'ye yapılan $r$ doğum günü saldırısının, her biri $r$ bloklu olan ve $H$ altında aynı değeri alan $2^r$ girdi verdiğini gösterin. Her saldırı, bir öncekinin ulaştığı zincir değerinden başlar. Bu, $h$'nin yaklaşık kaç hesaplamasını gerektirir?
2. $G$, çıktıları $n'$ bitlik herhangi bir özet fonksiyonu olsun ve $K(x) = H(x) \,\|\, G(x)$'in çıktıları $n + n'$ bitlik olsun. Yaklaşık $(n'/2) \cdot 2^{n/2} + 2^{n'/2}$ hesaplamayla $K$'nin bir çakışmasını bulun. Bunu $n + n'$ bite yapılan doğum günü saldırısıyla karşılaştırın.
:::

::: exercise exr:hmsg-cgh {level=4 source=canettigoldreichhalevi2004}
Rastgele kâhin modelinde güvenli olan ve kâhininin çıktıları $\ell$ bitlik olan bir imza şemasından başlayın. Yeni imzalayan önce $m$ mesajını en çok $\lvert m \rvert$ bitlik bir $P$ programı olarak okur. Programlar yalın programlardır: kâhini sorgulayamazlar. İmzalayan $P$'yi, kelime olarak yazılmış $t = \lvert m \rvert + \lambda$ girdi üzerinde, $1, 2, \ldots, t$ için, sabit bir polinom sayıda adım çalıştırır. Hepsi için $P(j) = H(j)$ ise gizli anahtarını verir. Aksi hâlde eskisi gibi imzalar.

1. Bir $P$ programını sabit tutun. Bütün $j \le t$ için $P(j) = H(j)$ olmasının olasılığının $2^{-\ell t}$ olduğunu gösterin. En çok $\lvert m \rvert$ bitlik bütün programlar üzerinden toplayın ve yeni şemanın modelde güvenli kaldığı sonucuna varın.
2. $H$'nin yerine kısa bir programı olan bir $H^s$ fonksiyon ailesi konsun. Gizli anahtarı elde eden bir saldırgan verin.
3. Bu neden kullanımdaki şemalara bir saldırı değildir?
:::
