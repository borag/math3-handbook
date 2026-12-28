---
title: Simülatör
source: content/C9-cryptography/09-zero-knowledge/02-zkpf-simulator.md
source_hash: "044eabc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.1'in ispatı dürüst doğrulayıcıya hiçbir şey öğretmez, çünkü Victor, Peggy cevap vermeden önce $b$ bitini bilir. Ama kuralları çiğneyen bir doğrulayıcı bir şey öğrenebilir. Victor başka bir yerde bulduğu bir $H$ çizgesini gönderebilir ve o zaman Peggy ona $H$'nin $G_0$'a izomorf olup olmadığını söyler (@exr:zkpf-leak). Demek ki “hiçbir şey öğretmez” sözünün bir tanımı, dürüst olsun olmasın her doğrulayıcıdan söz etmelidir. Bu kısım tanımı ve onu karşılayan bir ispatı verir.

## Çizge izomorfizması için ispat

Ortak girdi, $n$ köşeli bir $G_0, G_1$ çizge çiftidir. İspatlayıcı, $G_1 = \sigma(G_0)$ olan bir $\sigma$ permütasyonunu bilir. Bir tur dört adımdan oluşur.

1. $\mathcal{P}$ düzgün dağılımlı bir $\pi$ permütasyonu çeker ve $H = \pi(G_0)$ gönderir.
2. $\mathcal{V}$ bir $c$ biti gönderir. İspatlayıcı 0 dışındaki her mesajı 1 olarak okur.
3. $\mathcal{P}$, $c = 0$ ise $\psi = \pi$, $c = 1$ ise $\psi = \pi \circ \sigma^{-1}$ gönderir.
4. $\mathcal{V}$, $\psi(G_c) = H$ ise kabul eder.

Dürüst ispatlayıcı her zaman geçer, çünkü $(\pi \circ \sigma^{-1})(G_1) = \pi(G_0) = H$ olur. Çizgeler izomorf değilse $H$ bunlardan en çok birine izomorftur, bu yüzden $c$'nin en az bir değeri için hiçbir cevap geçmez. Dürüst doğrulayıcı $c$'yi düzgün dağılımla ve $H$'den bağımsız olarak çeker, bu yüzden en çok $1/2$ olasılıkla kabul eder. Kısım 9.1'deki gibi, art arda $k$ turla sağlamlık hatası $2^{-k}$ olur.

Doğrulayıcı her turda $G_0$'ın düzgün dağılımlı bir kopyası olan $H$'yi ve $G_0$'ı ya da $G_1$'i ona gönderen bir permütasyonu görür. Victor böyle bir ikiliyi kendisi yapabilirdi: $\psi$ çekip $H = \psi(G_c)$ alarak. Tek sorun sıradır. Gerçek turda önce $H$, sonra $c$ gelir ve hile yapan bir Victor $c$'yi $H$'ye bakarak seçebilir.

## Görünümler ve simülatörler

Bir doğrulayıcının bir konuşmanın sonunda elinde olan şey görünümüdür: girdi, kendi rastgele seçimleri ve aldığı mesajlar. Sonradan hesapladığı her şey görünümünün bir fonksiyonudur. Demek ki tanığı olmayan verimli bir makine doğru dağılımda görünümler üretebiliyorsa, doğrulayıcı o makineyi kendisi çalıştırabilirdi ve konuşma ona hiçbir şey öğretmemiştir.

::: definition def:zkpf-zero-knowledge (Sıfır bilgi)
$(\mathcal{P}, \mathcal{V})$, $L$ için bir etkileşimli ispat olsun; burada $\mathcal{P}$, $(x, w) \in R$ olan bir $w$ tanığı alır. $\mathcal{V}^*$, doğrulayıcıyı oynayan ve tavsiyesi denen ek bir $z$ girdisi alan herhangi bir verimli algoritma olsun. $\mathrm{View}_{\mathcal{V}^*}(x, w, z)$ görünümü, $x$'in, $z$'nin, $\mathcal{V}^*$'ın rastgele seçimlerinin ve $\mathcal{V}^*$'ın $\mathcal{P}(x, w)$'den aldığı mesajların listesidir. $\mathcal{V}^*$ için bir simülatör, $(x, z)$ alan ve $\lvert x \rvert$ cinsinden polinom olan bir beklenen sürede çalışan bir $\mathcal{S}$ algoritmasıdır. İspat

1. her verimli $\mathcal{V}^*$ için, bütün $(x, w) \in R$ ve bütün $z$ değerleri için $\mathcal{S}(x, z)$'nin dağılımı $\mathrm{View}_{\mathcal{V}^*}(x, w, z)$'ninkiyle aynı olacak biçimde bir $\mathcal{S}$ simülatörü varsa mükemmel sıfır bilgilidir;
2. bunun yerine iki dağılım arasındaki toplam varyasyon uzaklığı, ihmal edilebilir bir $\nu$ fonksiyonu için en çok $\nu(\lvert x \rvert)$ ise istatistiksel sıfır bilgilidir;
3. bunun yerine her verimli $\mathcal{D}$ ayırt edicisi için $\lvert \Pr[\mathcal{D}(x, w, z, \mathcal{S}(x, z)) = 1] - \Pr[\mathcal{D}(x, w, z, \mathrm{View}_{\mathcal{V}^*}(x, w, z)) = 1] \rvert$ avantajı, ihmal edilebilir bir $\nu$ fonksiyonu için en çok $\nu(\lvert x \rvert)$ ise hesaplamalı sıfır bilgilidir.

Bu üç özellikten birini taşıyan bir etkileşimli ispata **sıfır bilgi ispatı** (zero-knowledge proof) denir.
:::

Tanığı da, ispatlayıcıyla bir konuşması da olmayan bu algoritma **simülatör**dür (simulator). $\mathcal{V}^*$'ı alt program olarak çalıştırabilir, durumunu saklayabilir ve onu saklanan bir durumdan yeniden başlatabilir. Gerçek bir doğrulayıcı bunu ispatlayıcıya yapamaz ve simülatör gücünü bu tek farktan alır. Hesaplamalı biçimde ayırt edici $w$ tanığını da alır, bu yüzden simüle edilen görünüm $w$ kullanan bir testten bile geçmelidir. @def:secd-indistinguishable tanımının sözleri, $\lambda$ yerine $\lvert x \rvert$ ile uyar. Tanım her doğrulayıcı için bir simülatör ister. Doğrulayıcı herhangi bir polinom sürede çalışabilir ve simülatör polinom bir çarpan kadar daha uzun sürebilir.

Yukarıdaki ispatın simülatörü, kopyayı yapmadan önce meydan okumayı tahmin eder. Doğrulayıcı tahmin edilen biti sorarsa simülatör turu tutar. Sormazsa doğrulayıcıyı saklanan durumuna geri koyar ve yeniden dener.

::: algorithm alg:zkpf-isomorphism (Çizge izomorfizması ispatının simülatörü)
1. girdi: $G_0, G_1$ çizgeleri ve bir turun ilk mesajından önceki durumu saklanmış bir $\mathcal{V}^*$ doğrulayıcısı
2. tekrarlayın:
3. $\quad$ bir $c'$ biti ve düzgün dağılımlı bir $\psi$ permütasyonu çekin ve $H := \psi(G_{c'})$ alın
4. $\quad$ $\mathcal{V}^*$'ı saklanan durumdan $H$ mesajı üzerinde çalıştırın; $c$, 0 ya da 1 olarak okunan cevabı olsun
5. $\quad$ $c = c'$ ise $H$ ve $\psi$ mesajlarını ve $\mathcal{V}^*$'ın yeni durumunu döndürün
6. $\quad$ aksi hâlde yeni durumu unutun
:::

Kod, $H$'den $c$'ye bir kural olarak verilen bir doğrulayıcı için bir gerçek turu ve simülatörü içerir.

```go file=examples/C9/zkproofs/iso.go region=isomorphism
// Round runs one round of the proof that G1 = sigma(G0). The prover draws
// pi and sends H = pi(G0). The verifier v picks c. The prover answers psi
// with psi(G_c) = H: psi = pi for c = 0, and pi after sigma^-1 for c = 1.
func Round(g0, g1 Graph, sigma Perm, v Verifier, r *rand.Rand) (View, bool) {
    pi := RandomPerm(g0.N, r)
    h := pi.Apply(g0)
    c := v(h)
    psi := pi
    if c == 1 {
        psi = sigma.Inverse().Then(pi)
    }
    gc := []Graph{g0, g1}[c]
    return view(h, c, psi), psi.Apply(gc) == h
}

// Simulate makes a view without sigma. It guesses the challenge c', draws
// psi and sends H = psi(G_c'), and keeps the try if the verifier asks c'.
// It returns the view and the number of tries.
func Simulate(g0, g1 Graph, v Verifier, r *rand.Rand) (View, int) {
    for tries := 1; ; tries++ {
        c := r.IntN(2)
        psi := RandomPerm(g0.N, r)
        h := psi.Apply([]Graph{g0, g1}[c])
        if v(h) == c {
            return view(h, c, psi), tries
        }
    }
}
```

::: theorem thm:zkpf-graph-isomorphism (Çizge izomorfizmasının mükemmel bir sıfır bilgi ispatı vardır)
Art arda $k$ turlu çizge izomorfizması ispatı, izomorf çizge çiftleri kümesi için sağlamlık hatası $2^{-k}$ olan bir etkileşimli ispattır. Mükemmel sıfır bilgilidir. $t$ sürede çalışan bir doğrulayıcı için simülatör ortalama $2k$ deneme yapar ve beklenen çalışma süresi $O(k(t + n^2))$'dir.
:::

::: proof
Tamlık ve sağlamlık yukarıda gösterildi. Verimli bir $\mathcal{V}^*$ doğrulayıcısını ve bir $z$ tavsiyesini sabit tutun. $\mathcal{S}$ simülatörü önce $\mathcal{V}^*$'ın $r$ rastgele seçimlerini $\mathcal{V}^*$ gibi çeker. Sonra @alg:zkpf-isomorphism algoritmasını tur 1, 2 ve böyle devam ederek tur $k$ için, her seferinde önceki turun bıraktığı durumdan çalıştırır. Sonunda $x$, $z$, $r$ ve $H_1, \psi_1, \ldots, H_k, \psi_k$ mesajlarını döndürür.

Hem gerçek görünüm hem de $\mathcal{S}$'nin çıktısı, dağılımları aynı olan $x$, $z$ ve $r$ ile başlar. Olasılığın zincir kuralı gereğince her seferinde bir turu karşılaştırmak yeter. $r$'yi ve $i$'inci turdan önceki turların mesajlarını sabit tutun ve $(H_i, \psi_i)$'nin dağılımının ikisinde de aynı olduğunu gösterin. Bunların hepsi sabitken $\mathcal{V}^*$'ın $i$'inci turdaki cevabı, $H$ kopyasının 0 ve 1 değerlerini alan bir $c = f(H)$ fonksiyonudur. Şöyle tanımlayalım:
$$ T = \{ (h, \psi) : \psi(G_{f(h)}) = h \} . $$
Gerçek turda $\pi$, $n!$ permütasyon arasında düzgün dağılır ve ispatlayıcı $h = \pi(G_0)$ ile adım 3'teki $\psi$'yi gönderir. $(h, \psi)$ ikilisi $T$ içindedir. $\pi$'den $(h, \psi)$'ye giden dönüşüm $T$ üzerine birebir örtendir: $(h, \psi) \in T$ elemanından $f(h) = 0$ ise $\pi = \psi$, $f(h) = 1$ ise $\pi = \psi \circ \sigma$ elde ederiz ve $G_1 = \sigma(G_0)$ olduğu için bu $\pi$, $G_0$'ı $h$'ye gönderir. Demek ki gerçek ikili $T$ üzerinde düzgün dağılır ve $\lvert T \rvert = n!$ olur.

Simülatör bir denemede $(c', \psi)$'yi $2 \cdot n!$ ikili arasından düzgün dağılımla çeker ve denemeyi ancak ve ancak $(\psi(G_{c'}), \psi) \in T$ ise tutar. $T$'nin her $(h, \psi)$ elemanı tek bir ikiliden, $c' = f(h)$ olandan gelir. Demek ki bir deneme $n!/(2 \cdot n!) = 1/2$ olasılıkla tutulur ve tutulan ikili $T$ üzerinde düzgün dağılır. Bu, gerçek turun dağılımıdır. Bir turdaki deneme sayısının dağılımı, ortalaması 2 olan geometrik dağılımdır, bu yüzden $k$ tur ortalama $2k$ deneme gerektirir. Bir deneme $\psi$ ve $H$ için $O(n^2)$ adıma, $\mathcal{V}^*$'ın çalıştırılması için en çok $t$ adıma mal olur; bu da süre sınırını verir.
:::

Simülatörün bir beklenen çalışma süresi vardır, sabit bir sınırı yoktur. Bir turda $m$ denemeden sonra durup “başarısız” döndürürse kesin polinom zamanda çalışır ve çıktısı gerçek görünümden yalnızca bir tur başarısız olduğunda farklıdır. Bunun olasılığı en çok $k 2^{-m}$'dir, bu yüzden $m = \lvert x \rvert$ ile ispat, kesin bir süre sınırıyla istatistiksel sıfır bilgilidir. Simülatör sağlamlığı bozmaz. $H$'yi $c$'yi öğrendikten sonra seçebilmesinin tek nedeni $\mathcal{V}^*$'ı yeniden başlatabilmesidir; gerçek bir konuşmada ise $c$, $H$'den sonra gelir ve bu geri alınamaz.

::: example ex:zkpf-house (Ev çizgesi için simüle edilmiş bir konuşma)
@fig:zkpf-isomorphism içindeki çizgeleri alın: $G_0$, kenarları $01, 04, 12, 13, 23, 34$ olan evdir ve $\sigma = (2, 4, 1, 0, 3)$ için $G_1 = \sigma(G_0)$'ın kenarları $01, 03, 04, 14, 23, 24$'tür. $\mathcal{V}^*$ doğrulayıcısı ancak ve ancak $H$, $01$ kenarını içeriyorsa $c = 1$ sorar. Evin tam olarak iki otomorfizması vardır: birim ve $(4, 3, 2, 1, 0)$ yansıması. Bu yüzden $5!/2 = 60$ kopyası vardır ve bunların 36'sı $01$ kenarını içerir.

Şeklin gerçek turunda $\pi = (2, 4, 0, 1, 3)$, kenarları $01, 04, 13, 14, 23, 24$ olan $H$'yi verir. $H$, $01$'i içerir, bu yüzden $\mathcal{V}^*$ $c = 1$ sorar ve ispatlayıcı $\psi = \pi \circ \sigma^{-1} = (1, 0, 2, 3, 4)$ cevabını verir. Simülatör $\sigma$'yı bilmez. Koddakine benzer bir programın dört turluk bir çalıştırmasından ilk altı denemesi şöyledir.

| deneme | $c'$ | $\psi$ | $H = \psi(G_{c'})$ | $\mathcal{V}^*(H)$ | tutuldu mu |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | $(3, 0, 2, 4, 1)$ | $02, 03, 04, 13, 14, 24$ | 0 | evet, tur 1 |
| 2 | 0 | $(4, 1, 0, 2, 3)$ | $01, 02, 12, 14, 23, 34$ | 1 | hayır |
| 3 | 1 | $(1, 3, 4, 0, 2)$ | $01, 04, 12, 13, 23, 24$ | 1 | evet, tur 2 |
| 4 | 0 | $(4, 0, 3, 1, 2)$ | $01, 03, 04, 12, 13, 24$ | 1 | hayır |
| 5 | 1 | $(3, 2, 1, 0, 4)$ | $01, 03, 14, 23, 24, 34$ | 1 | evet, tur 3 |
| 6 | 0 | $(0, 3, 2, 1, 4)$ | $03, 04, 12, 13, 14, 23$ | 0 | evet, tur 4 |

Her denemede $H$, $c'$ ne olursa olsun, evin düzgün dağılımlı bir kopyasıdır. Bu yüzden $\mathcal{V}^*$, $36/60 = 3/5$ olasılıkla 1 sorar ve bir deneme $\frac12 \cdot \frac25 + \frac12 \cdot \frac35 = \frac12$ olasılıkla tutulur. Tutulan satırlar, dağılımı gerçek turlarınki olan dört turun görünümleridir.
:::

@fig:zkpf-simulator aynı karşılaştırmayı dört köşeli daha küçük yol için, kesin sayımla ve her türden 10 000 turluk bir çalıştırmayla gösterir.

::: figure fig:zkpf-simulator {fig=c9-zkpf-simulator width=0.95}
$G_0$'ın $0, 1, 2, 3$ yolu ve $\sigma = (2, 0, 3, 1)$ olmak üzere $G_1 = \sigma(G_0)$ olduğu ispatın gerçek ve simüle edilmiş turları. Doğrulayıcı ancak ve ancak $H$, $01$ kenarını içeriyorsa $c = 1$ sorar. Her sütun çifti 12 $H$ kopyasından birine aittir ve sütunlar 10 000 gerçek ve 10 000 simüle edilmiş turu kopyalarına göre sayar. Program ayrıca 24 gerçek görünümün hepsini ve simülatörün tutulan 24 denemesinin hepsini listeler ve iki listenin eşit olduğunu doğrular. Sütunlar, $10\,000/12$ yüksekliğindeki kesikli çizginin çevresinde yalnızca rastlantıyla farklıdır.
:::

Neden $k$ kopya ve $k$ bitlik bir meydan okumayla $k$ turun hepsini bir kerede çalıştırmıyoruz? Sağlamlık hatası yine $2^{-k}$ olur (@exr:zkpf-parallel). Ama o zaman yukarıdaki simülatör $k$ bitin hepsini birlikte tahmin etmelidir ve ortalama $2^k$ deneme gerektirir. Kısım 9.4 bu soruya geri döner.

::: check chk:zkpf-simulator
1. Bir doğrulayıcı her zaman $c = 0$ gönderiyor. Simülatör nasıl davranır ve bir tur için ortalama kaç deneme gerektirir?
2. Simülatör $\sigma$ olmadan kabul edilen konuşmalar üretir. Bu neden sağlamlıkla çelişmez?
3. Simülatör her turda 40 denemeden sonra duruyor. $k = 100$ tur için gerçek görünüme toplam varyasyon uzaklığını sınırlayın.
:::
