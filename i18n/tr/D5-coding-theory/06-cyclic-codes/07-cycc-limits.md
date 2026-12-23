---
title: "Devirli kodların simetrileri"
source: content/D5-coding-theory/06-cyclic-codes/07-cycc-limits.md
source_hash: "cd178ca4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2 otomorfizma grubunu ikili kodlar için tanımladı (@def:lcod-automorphism). $q > 2$ için bu kısımda, skalerler olmadan, yalnızca konumların permütasyonlarını kullanırız.

## Çarpan permütasyonları

$\gcd(u, n) = 1$ olan $u$ için $\mu_u$, $i$ konumundaki harfi $ui$ konumuna taşıyan permütasyon olsun.

::: proposition prop:cycc-multiplier (Çarpan permütasyonları) {lean="none: rests on thm:cycc-zeros"}
$\gcd(n, q) = 1$ olsun ve $C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve tanımlayıcı kümesi $T$ olan devirli bir kod olsun.

1. $\gcd(u, n) = 1$ için $\mu_u$, $C$'yi tanımlayıcı kümesi $u^{-1} T$ olan devirli kodun üzerine gönderir.
2. $\mu_q$ permütasyonu $C$'yi kendisinin üzerine gönderir.
3. Kaydırma ve $\mu_q$, $C$'yi kendisinin üzerine gönderen $n m$ permütasyonluk bir grup üretir; burada $m$, $q$'nun $n$ modülündeki mertebesidir.
:::

::: proof
1. $c' = \mu_u(c)$ olsun. @eq:cycc-multiplier içindeki gibi, her $j$ için $C'_j = C_{uj}$'dir. Demek ki ancak ve ancak her $j \in T$ için $C_j = 0$ ise her $j \in u^{-1} T$ için $C'_j = 0$ olur. Şimdi @thm:cycc-zeros teoreminin 2. maddesini kullanın.
2. $T$ kümesi siklotomik yan kümelerin bir birleşimidir, dolayısıyla $q^{-1} T = T$'dir.
3. $\mathbb{Z}/n\mathbb{Z}$ üzerindeki $i \mapsto q^a i + b$ dönüşümleri bileşke altında kapalıdır ve onları kaydırma ile $\mu_q$ üretir. Dönüşüm, 0'daki değeri olan $b$'yi ve sonra $n$ modülünde $q^a$'yı belirler. Demek ki bunlardan $n m$ tane vardır.
:::

Polinomlar cinsinden $\mu_q$, $c(x) \mapsto c(x^q)$ dönüşümüdür. Devirli sırasıyla $\mathcal{G}_{23}$ için bu, $23 \cdot 11 = 253$ otomorfizma verir. Karesel kalan kodlarında $u \in Q$ olan her $\mu_u$ bir otomorfizmadır, çünkü $u^{-1} Q = Q$'dur.

## Gleason ve Prange teoremi

Genişletilmiş bir karesel kalan kodunun daha çok simetrisi vardır. Eklenen konuma $\infty$ deyin. Orada öteki harflerin toplamı durur, dolayısıyla genişletilmiş kodun her kelimesinin ağırlığı çift sayıdır. Konumlar artık $\mathbb{Z}/p\mathbb{Z} \cup \{\infty\}$'dur.

::: proposition prop:cycc-gleason-prange (Gleason ve Prange) {lean="none: the action of the projective special linear group on the extended quadratic residue codes is not in Mathlib; the proof is long"}
$C$, uzunluğu bir $p$ asalı olan ikili bir karesel kalan kodu olsun ve $a, b, c, d \in \mathbb{Z}/p\mathbb{Z}$, $ad - bc = 1$ koşulunu sağlasın. O zaman konumların $i \mapsto (a i + b)/(c i + d)$ permütasyonu, genişletilmiş $\widehat{C}$ kodunun bir otomorfizmasıdır. Burada $\infty$, $a/c$'ye gider, $ci + d = 0$ olan bir $i$ konumu $\infty$'a gider ve $c = 0$ için $\infty$ konumu sabit kalır.
:::

Bunu ispatlamıyoruz. Bir ispat [@macwilliams1977, Bölüm 16] içindedir. $c = 0$ için dönüşümler $i \mapsto a^2 i + ab$'dir ve bunlar kaydırmadan ve $u = a^2 \in Q$ olan $\mu_u$'dan gelir. Yeni olan $i \mapsto -1/i$'dir. Kısım 6.6'daki tablonun on iki kodu için `TestResidue` onu bir tabana uygular ve sonucu doğrular.

::: corollary cor:cycc-odd-distance (En küçük uzaklık tek sayıdır) {lean="none: rests on prop:cycc-gleason-prange"}
İkili bir karesel kalan kodunun en küçük uzaklığı tek sayıdır. Demek ki @thm:cycc-square-root, $d$ en küçük uzaklık olduğunda da geçerlidir.
:::

::: proof
$w$, $\widehat{C}$'nin sıfırdan farklı kelimelerinin en küçük ağırlığı olsun. Bu sayı çifttir. @prop:cycc-gleason-prange önermesindeki dönüşümler her konumu öteki her konuma götürebilir. Bunlardan biri, böyle bir kelimenin sıfırdan farklı bir harfini $\infty$ konumuna taşır. Bu harfi silmek, $C$'nin ağırlığı $w - 1$ olan bir kod kelimesini verir. $C$'nin sıfırdan farklı hiçbir kod kelimesinin ağırlığı daha küçük değildir, çünkü genişletme ağırlığa en çok 1 ekler. Demek ki en küçük uzaklık $w - 1$'dir.
:::

$p = 23$ için @prop:cycc-gleason-prange önermesindeki dönüşümler $23 (23^2 - 1)/2 = 6072$ elemanlı bir grup oluşturur. $\mathcal{G}_{24}$'ün otomorfizma grubu, $244823040$ elemanlı $M_{24}$ Mathieu grubudur [@macwilliams1977].

## Açık olan soru ve sırada olanlar

Uzun karesel kalan kodlarının oranı $1/2$'ye yakındır, ama karekök sınırı $d/p$ için yalnızca yaklaşık $1/\sqrt{p}$ verir ve bu 0'a yakınsar. Uzunlukları sonsuza ıraksayan, oranları ve $d/n$ göreli uzaklıkları pozitif bir sayının üstünde kalan devirli kodlar var mıdır? Bu, Aralık 2026 itibarıyla açık bir sorudur. Martínez-Pérez ve Willems [@martinezperez2006] onu inceler.

Bu bölüm, $\gcd(n, q) > 1$ olan yinelenen köklü devirli kodları dışarıda bırakır. Kısım 6.2 ve 6.3'ün sonuçları, $2^s$ sayımı dışında, onlar için de geçerlidir, ama bir idempotent bulunmayabilir (@exr:cycc-repeated). Bölüm ayrıca ardışık sıfırlardan gelen sınırları ve çözmeyi de dışarıda bırakır; bunlar Bölüm 7 ve 8'de gelir.

## Bir asal modülünde kareler {#sec:cycc-link-t1 link=T1}

T1, bu kodlara adını veren [[quadratic-residue|karesel kalanları]] inceler. Orada Euler'in bir ölçütü ve karesel karşılıklılık yasası, bütün $q$ ve $p$ asalları için $q$'nun $p$ modülünde bir kare olup olmadığına karar verir. $q = 3$ için cevap $p \equiv \pm 1 \pmod{12}$'dir ve $p = 11$ ilk durumdur.

::: check chk:cycc-limits
1. $C$, uzunluğu 15 olan ikili devirli bir kod olsun. @prop:cycc-multiplier kaç otomorfizma verir?
2. Uzunluğu 7 olan ve $T = \{1, 2, 4\}$ olan ikili devirli bir kod için $\mu_3(C)$ kodunu bulun.
3. $p = 47$ için genişletilmiş kodun en küçük ağırlığı 12'dir. Karesel kalan kodunun en küçük uzaklığının 11 olduğunu hangi ifade verir?
:::
