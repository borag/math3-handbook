---
title: Konuşma olarak ispat
source: content/C9-cryptography/09-zero-knowledge/01-zkpf-opening.md
source_hash: "b9d4ae0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kitaptaki ispat, herkesin satır satır kontrol edebileceği bir metindir ve onu okuyan herkesi ikna eder. Bir ispat bundan başka bir şey olabilir mi? Peggy'nin iki $G_0$ ve $G_1$ çizgesinin izomorf olmadığını iddia ettiğini varsayalım. Victor gizlice bir madenî para atar, paranın seçtiği $G_0$ ya da $G_1$ çizgesini rastgele yeniden etiketler ve sonucu Peggy'ye gösterir. Peggy bunun hangi çizgeden geldiğini her zaman söyleyebiliyorsa iki çizge farklıdır. İzomorf olsalardı yeniden etiketlenen çizge paranın hiçbir izini taşımaz ve Peggy yalnızca tahmin edebilirdi.

Bu ispat bir konuşmadır ve yalnızca soruları soran kişiyi ikna eder. Küçük bir olasılıkla başarısız olabilir. Buna karşılık bilinen her metinden çok daha kısa olabilir ve bu bölümde ilerleyince göreceğimiz gibi, önermenin doğru olduğu olgusu dışında her şeyi gizleyebilir.

## Etkileşimli ispatlar

Bir önerme bir $x$ kelimesidir ve doğru önermeler kelimelerden oluşan bir $L$ kümesi oluşturur. İki algoritma $x$ hakkında konuşur. $\mathcal{P}$ ispatlayıcısı, $\mathcal{V}$ doğrulayıcısını $x \in L$ olduğuna ikna etmek ister. Her biri kendi rastgele seçimleriyle sırayla mesaj gönderirler ve sonunda $\mathcal{V}$ kabul eder ya da reddeder. $\mathcal{V}$'nin çıktısı için $\langle \mathcal{P}, \mathcal{V} \rangle(x)$ yazarız; bu, değerleri kabul ve ret olan bir rastgele değişkendir.

::: definition def:zkpf-interactive-proof (Etkileşimli ispat)
Kelimelerden oluşan bir $L$ kümesi için bir **etkileşimli ispat** (interactive proof), ortak bir $x$ girdisi üzerinde mesaj alışverişi yapan bir $(\mathcal{P}, \mathcal{V})$ algoritma çiftidir. Burada $\mathcal{V}$, çalışma süresi $\lvert x \rvert$ uzunluğu cinsinden polinom olan olasılıksal bir algoritmadır. $\lvert x \rvert$'in, değerleri $[0, 1)$ içinde olan bir $\varepsilon$ fonksiyonu için iki özelliği vardır.

1. Tamlık: her $x \in L$ için $\Pr[\langle \mathcal{P}, \mathcal{V} \rangle(x) = \text{kabul}] = 1$ olur.
2. Sağlamlık: her $x \notin L$ ve süresi üzerinde hiçbir sınır olmayan her $\mathcal{P}^*$ algoritması için $\Pr[\langle \mathcal{P}^*, \mathcal{V} \rangle(x) = \text{kabul}] \le \varepsilon(\lvert x \rvert)$ olur.

$\varepsilon$ sayısına ispatın **sağlamlık hatası** (soundness error) denir.
:::

Doğrulayıcı verimli olmalıdır, çünkü kontrol eden bir kişinin yerini tutar. İspatlayıcının sınırı yoktur, bu yüzden doğrulayıcıdan daha çok şey bilen bir kişinin yerini tutabilir. Tamlık dürüst ispatlayıcıdan söz eder, sağlamlık ise dürüst olsun olmasın bütün ispatlayıcılardan söz eder. Sağlamlık hatası $\varepsilon = 1/2$ olan bir ispat, aşağıda gördüğümüz gibi, ancak tekrardan sonra işe yarar.

İspatlayıcı verimli olduğunda yardıma ihtiyacı vardır: $x$ için bir $w$ tanığı, örneğin izomorf iki çizge için bir yeniden etiketleme. O zaman $L$, sabit bir $R$ bağıntısında tanığı olan $x$'lerin kümesidir ve $\mathcal{P}$, $(x, w) \in R$ olan $(x, w)$'yi alır. Sağlamlık yine her $\mathcal{P}^*$ ve her $x \notin L$ için bir şey söyler.

## İzomorf olmayan iki çizge

Burada çizgelerin köşe kümesi $\{0, 1, \ldots, n - 1\}$'dir. Köşelerin bir $\pi$ permütasyonu, bir $G$ çizgesini, kenarları $G$'nin $uv$ kenarları için $\pi(u)\pi(v)$ olan $\pi(G)$ çizgesine gönderir. Bir $\pi$ için biri diğerinin $\pi$ altındaki görüntüsüyse iki çizge izomorftur (@def:graph-isomorphism). Bir permütasyonu $(\pi(0), \ldots, \pi(n - 1))$ listesi olarak yazarız.

İzomorf olmama ispatı üç adımlı tek bir turdan oluşur. Ortak girdi, $n$ köşeli bir $G_0, G_1$ çizge çiftidir.

1. $\mathcal{V}$ bir $b$ biti ve köşelerin düzgün dağılımlı bir $\pi$ permütasyonunu çeker ve $H = \pi(G_b)$ gönderir.
2. $\mathcal{P}$, $H$'nin $G_{b'}$ çizgesine izomorf olduğu $b'$ bitini cevap olarak verir. $H$ ikisine de izomorfsa 0 cevabını verir.
3. $\mathcal{V}$, $b' = b$ ise kabul eder.

::: proposition prop:zkpf-non-isomorphism (İzomorf olmayan iki çizge için ispat)
$G_0$ ve $G_1$ izomorf değilse dürüst ispatlayıcı $\mathcal{V}$'nin 1 olasılıkla kabul etmesini sağlar. İzomorflarsa her $\mathcal{P}^*$ ispatlayıcısı $\mathcal{V}$'nin tam olarak $1/2$ olasılıkla kabul etmesini sağlar.
:::

::: proof
Çizgeler izomorf olmasın. $H = \pi(G_b)$ çizgesi $G_b$'ye izomorftur. $G_{1-b}$'ye izomorf değildir, çünkü böyle bir izomorfizma $G_b$'den $G_{1-b}$'ye bir izomorfizma verirdi. Bu yüzden dürüst ispatlayıcı $b' = b$ cevabını verir.

Bir $\tau$ permütasyonu için $G_1 = \tau(G_0)$ olsun. $b = 1$ için $H = \pi(\tau(G_0)) = (\pi \circ \tau)(G_0)$ olur. $\pi \mapsto \pi \circ \tau$ dönüşümü permütasyonlar kümesinin kendisine birebir örten bir dönüşümüdür, bu yüzden $\pi$ düzgün dağılıyorsa $\pi \circ \tau$ da düzgün dağılır. Dolayısıyla $H$'nin dağılımı, $b = 0$ için de $b = 1$ için de, düzgün dağılımlı bir $\rho$ için $\rho(G_0)$'ın dağılımıdır. Demek ki $H$, $b$'den bağımsızdır. $\mathcal{P}^*$'ın $b'$ cevabı, $H$'nin ve $\mathcal{P}^*$'ın rastgele seçimlerinin bir fonksiyonudur; bu seçimler de $b$'den bağımsızdır. Dolayısıyla bu seçimler için $r$ yazarsak şu elde edilir:
$$ \Pr[b' = b] = \sum_{h, r} \Pr[H = h, R = r] \, \Pr[b = b'(h, r) \mid H = h, R = r] = \sum_{h, r} \Pr[H = h, R = r] \cdot \tfrac12 = \tfrac12 . $$
:::

Demek ki bu kısmın ispatı, izomorf olmayan çizge çiftleri kümesi için sağlamlık hatası $1/2$ olan bir etkileşimli ispattır. Dürüst ispatlayıcı izomorfluğa karar vermek zorundadır ve tanım onun süresine hiçbir sınır koymaz.

::: example ex:zkpf-path-star (Bir yol ve bir yıldızla bir tur)
$G_0$, kenarları $01, 12, 23$ olan yol ve $G_1$, kenarları $01, 02, 03$ olan yıldız olsun. Victor $b = 1$ ve $\pi = (2, 0, 3, 1)$ çeker ve kenarları $\pi(0)\pi(1) = 20$, $\pi(0)\pi(2) = 23$ ve $\pi(0)\pi(3) = 21$, yani $02, 12, 23$ olan $H = \pi(G_1)$ çizgesini gönderir. Peggy, 2 köşesinin üç komşusu olduğunu görür. Yolda derecesi 3 olan köşe yoktur, bu yüzden $b' = 1$ cevabını verir ve Victor kabul eder. Burada dereceler yeterlidir. Başka çiftler için Peggy'nin çok daha fazla iş yapması gerekebilir ve ispat buna izin verir.
:::

## Tekrar

Turu, her seferinde yeni bir $b$ ve yeni bir $\pi$ ile, art arda $k$ kez çalıştırın ve $k$ turun hepsinde $b' = b$ ise $\mathcal{V}$ kabul etsin. Dürüst ispatlayıcı yine her turu kazanır. İzomorf çizgeler için herhangi bir $\mathcal{P}^*$ ispatlayıcısını ve ilk $i - 1$ turun herhangi mesajlarını sabit tutun. O zaman @prop:zkpf-non-isomorphism ispatı, bu geçmişle $i$'inci tura uygulanır: $b_i$ biti yenidir ve düzgün dağılır, $H_i$ de ondan bağımsızdır. Demek ki önceki turlar verildiğinde $i$'inci tur tam olarak $1/2$ olasılıkla, $k$ turun hepsi ise $2^{-k}$ olasılıkla kazanılır. Kırk tur hatayı $10^{-12}$'nin altına indirir.

Aynı argüman, sağlamlık hatası $\varepsilon$ olan her etkileşimli ispat için işler. $i$'inci turda, geçmişi sabit olan hileci ispatlayıcı, aynı $x \notin L$ için bir başka ispatlayıcıdır, bu yüzden en çok $\varepsilon$ olasılıkla kazanır. $k$ kez art arda tekrar $\varepsilon^k$ sağlamlık hatası verir. $k$ turun hepsinin bir kerede yapıldığı paralel tekrar zaman kazandırır. Sonraki kısımdaki çizge izomorfizması ispatı için $2^{-k}$ hatasını korur (@exr:zkpf-parallel), ama Kısım 9.4 başka bir özelliği nasıl kaybedebileceğini açıklar.

::: check chk:zkpf-opening
1. İzomorf olmama ispatında $G_0$ ve $G_1$ aynı çizgedir. Dürüst ispatlayıcı hangi cevabı verir ve $\mathcal{V}$ ne sıklıkta kabul eder?
2. Kaç tur, ispatın sağlamlık hatasını $10^{-6}$'nın altına indirir?
3. Bir doğrulayıcı $b$'yi gizli tutmayı unutuyor ve onu $H$ ile birlikte gönderiyor. @def:zkpf-interactive-proof içindeki hangi özellik sağlanmaz?
:::
