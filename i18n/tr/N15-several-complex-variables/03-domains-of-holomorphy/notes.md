---
title: "Notlar"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/notes.md
source_hash: "f3ceded6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hartogs 1906'da, bazı bölgelerin sınırda duran hiçbir fonksiyonu olmadığını buldu [@hartogs1906]. Cartan ile Thullen 1932'de, holomorfluk bölgelerinin holomorf dışbükey bölgeler olduğunu ispatladı [@cartanthullen1932]. Buradaki tarihçe, başka türlü söylenmediği yerde, Noguchi'nin kronolojisini izler [@noguchi2018]. Behnke ile Thullen 1934'te teorinin bir derlemesini yazdı ve bu derleme üç açık problem sayar: Levi'nin problemi, Cousin'in problemleri ve fonksiyonların yaklaştırılması. Oka onları 1936 ile 1953 arasındaki makalelerde çözdü. Kronolojiye göre ispatları 1943'te, yayımlamadığı raporlarda elindeydi. Holomorf dışbükeylik araçlarından biriydi.

Merker ile Porten'in derlemesi, @lem:dhol-radius lemmasındaki gibi Cauchy kestirimleriyle $K$'den örtüye geçişe Cartan ile Thullen'in akıl yürütmesi adını verir [@merkerporten2006].

Noguchi'nin kronolojisi @prop:dhol-oka-map önermesinin arkasındaki düşünceyi de anlatır: bir bölgeyi daha yüksek boyutlu bir polidiske gömün, problemi polidiske genişletin ve orada çözün [@noguchi2018]. Oka bunu ilk makalelerinde kullandı.

## Buradan nereye

Bölüm 4, $\lvert f \rvert$ fonksiyonlarının yerine daha geniş bir fonksiyon sınıfı koyar. Bu, her sınır noktasının yakınında test edilebilen bir dışbükeylik koşulu verir. Daha çok fonksiyon daha küçük örtüler verir, dolayısıyla @thm:dhol-cartan-thullen gereğince her holomorfluk bölgesi bu koşulu sağlar. Bölüm 5 ve 6 bu koşulun yeterli olduğunu ispatlar.

Kısım 6.5, fonksiyonları, kendi örtüsü olan kompakt bir kümenin yakınında yaklaştırır. Bölüm 10'da holomorf dışbükeylik, karmaşık manifoldların bir sınıfının tanımının bir parçası olur ve @cor:dhol-polyhedra sonucundaki analitik çokyüzlüler geri gelir.

## Bağlantı: dışbükey kümeler

Bu bölümdeki ispatlar bir noktanın kapalı dışbükey bir kümeden ayrılmasını iki kez kullanır: @prop:dhol-hull önermesinin 2. maddesinde ve @thm:dhol-reinhardt içinde logaritmalar için. N7, ayırma teoremini bütün normlu uzaylarda ispatlar, @cor:hahn-closed-convex. Holomorf dışbükeylik N7'nin düşüncesini başka fonksiyonlarla yineler: dışındaki her nokta ondan ayrılabiliyorsa bir küme dışbükeydir ve dışbükeyin ne anlama geldiğine fonksiyonların sınıfı karar verir.

## Başka kitaplar

Hörmander [@hormander1990], Range [@range1986] ve Krantz [@krantz2001] kitaplarında holomorfluk bölgeleri ve holomorf dışbükeylik üzerine bölümler vardır.

## Lean

Mathlib'de dışbükey örtüler `convexHull` olarak, bir noktanın kapalı dışbükey bir kümeden ayrılması `geometric_hahn_banach_closed_point` olarak vardır. Karmaşık doğrusal fonksiyonlar için olan biçim `RCLike.geometric_hahn_banach_closed_point`'tir [@mathlib2026]. Orada holomorf dışbükey örtüleri, holomorfluk bölgelerini ya da Cartan ile Thullen'in teoremini bulmadık. @exr:dhol-lean içinde dışbükey örtü ile tam fonksiyonlar buluşur ve bu, @prop:dhol-hull önermesinin 2. maddesidir.
