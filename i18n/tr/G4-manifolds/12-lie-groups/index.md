---
title: Lie gruplarına ilk bakış
source: content/G4-manifolds/12-lie-groups/index.md
source_hash: "6e04b711"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S^1 \subset \mathbb{C}$ birim çemberi pürüzsüz bir manifolddur ve bir gruptur. $e^{is} e^{it} = e^{i(s + t)}$ çarpımı her iki çarpanda da pürüzsüzdür. Birim kuaterniyonlar $S^3$ küresini oluşturur ve bu da yine bir manifold ve bir gruptur. Uzayın dönmeleri $SO(3)$ grubunu oluşturur. Bölüm 1 bu grubu, karşılıklı sınır noktaları yapıştırılmış bir yuvar olarak çizmişti (@fig:lgp-opening). Pürüzsüz işlemlere sahip, manifold olan bir gruba Lie grubu denir. Grubun birim elemandaki teğet uzayı bir parantez taşır ve bu küçük doğrusal nesne grubun büyük bir bölümünü denetler.

::: figure fig:lgp-opening {fig=g4-lgp-opening width=1.0}
Üç Lie grubu. (a) Birim karmaşık sayıların $S^1$ çemberi ve $e^{2\pi i k/12}$ noktaları; bu noktalar mertebesi $12$ olan bir alt grup oluşturur. (b) Birim kuaterniyonların $S^3$ küresi, $-1$ noktasından stereografik görüntüsüyle ve Hopf çemberleriyle çizilmiş: her çember, $\{ \cos t + \sin t \, i \}$ çember alt grubunun bir $q \, S^1$ yan kümesidir. (c) $SO(3)$ dönme grubu, yarıçapı $\pi$ olan bir yuvar olarak; karşılıklı bir sınır noktası çifti aynı dönmeyi gösterir.
:::

Kısım 12.1 Lie gruplarını tanımlar, ilk örnekleri verir ve her Lie grubunun yönlendirilebilir olduğunu ve teğet demetinin aşikâr olduğunu ispatlar. Kısım 12.2, Bölüm 3'teki matris gruplarını boyutları ve bileşenleriyle bir araya getirir ve $SU(2)$'nin $S^3$ olduğunu gösterir. Kısım 12.3, Lie cebirini sol değişmez vektör alanlarından kurar ve parantezin komütatör olduğu matris grupları için hesaplar. Kısım, $T^n$ ve $S^3$ için de Rham gruplarını hesaplayan değişmez formlarla biter.

Kısım 12.4, sol değişmez alanları tek parametreli alt gruplara integre eder ve üstel dönüşümü tanımlar. $SO(3)$ için bu dönüşüm Rodrigues formülüdür. $SL(2, \mathbb{R})$ için ise örten değildir. Kısım 12.5 homomorfizmalara döner, $\det e^A = e^{\operatorname{tr} A}$ eşitliğini ispatlar ve matris grupları için kapalı alt grup teoremini ispatlar. Kısım 12.6 pürüzsüz etkileri inceler ve kürelerin, projektif uzayların, Grassmann manifoldlarının ve hiperbolik düzlemin birer grup bölümü olarak yazılışını verir. Kısım 12.7, $S^3 \to SO(3)$ çift örtüsünü kurar ve $2\pi$ kadar dönmelerin oluşturduğu döngünün küçültülemediğini, bu döngünün iki katının ise küçültülebildiğini gösterir. Kısım 12.8, G2'deki kürenin ve hiperbolik düzlemin izometri gruplarını karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matris grubunun ya da dönüşüm grubunun Lie grubu olduğunu kontrol etmek ve boyutunu bulmak;
- küçük bir grubun sol değişmez alanlarını ve bir matris grubunun Lie cebirini parantezleriyle birlikte hesaplamak;
- $\mathfrak{so}(3)$, $\mathfrak{su}(2)$ ve $\mathfrak{sl}(2, \mathbb{R})$ içinde üstelleri hesaplamak ve $SL(2, \mathbb{R})$'nin bir elemanının üstel olup olmadığına karar vermek;
- bir homomorfizmanın türevini kullanmak ve kapalı bir alt grubun Lie cebirini bulmak;
- bir homojen uzayı $G/H$ bölümü olarak yazmak ve boyutunu hesaplamak;
- bir birim kuaterniyonu bir dönmeye, bir dönmeyi de birim kuaterniyona çevirmek, ayrıca $q$ ile $-q$'nun neden aynı dönmeyi verdiğini açıklamak;
- matris üstellerini ve kuaterniyon dönmelerini bilgisayarla hesaplamak ve sonuçları formüllerle test etmek.

## Ön koşullar

Bölüm 1: yuvar olarak dönme grubu ve Rodrigues formülü. Bölüm 3: batırmalar, dilim haritaları ve seviye kümeleri olarak matris grupları. Bölüm 5: integral eğrileri, akışlar, ilişkili alanlar ve Lie parantezi. Bölüm 6: aşikâr teğet demetler. Bölüm 11: bir taslakta kullanılan global Frobenius teoremi. G1'den topolojik gruplar ve bağlantılılık. G2'den hiperboloit modeli ve üç düzlemin izometri grupları. A1'den matris üsteli. A3'ten grup etkileri, yörüngeler ve sabitleyenler.
