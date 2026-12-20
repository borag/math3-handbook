---
title: Polinom zaman, NP ve indirgemeler
source: content/D12-algorithms/11-np-reductions/index.md
source_hash: "b1fbbfe3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Saniyede $10^9$ adım yapan bir bilgisayar, $n^3$ adımlık bir algoritmayı $n = 60$ büyüklüğünde bir girdi üzerinde bir milisaniyenin çok küçük bir kesrinde çalıştırır. $2^n$ adımlık bir algoritma aynı girdi için 36 yıldan fazla süre ister. $n!$ adımlık bir algoritma ise $n = 19$ iken bir yılı çoktan aşar. @fig:npc-opening üç eğriyi gösteriyor. Bölüm 8'deki gezgin satıcı problemi tablosu yaklaşık $2^n n^2$ adım alır ve bu problem için polinom zamanda çalışan bir algoritma bilinmiyor. Aynı durum bir çizgenin en büyük kliki için ve alt küme toplamı için de geçerlidir. Bu bölüm, bu problemlerin neden zor sayıldığını ve “zor” sözünün ne anlama geldiğini açıklar.

::: figure fig:npc-opening {fig=d12-npc-opening width=0.85}
Saniyede $10^9$ adımda $n^3$, $2^n$ ve $n!$ adımın saniye cinsinden süresi, logaritmik eksende. Noktalı çizgiler bir saniyeyi ve bir yılı gösterir. Üçüncü dereceden eğri $n \le 60$ için bir milisaniyenin altında kalır.
:::

Bölüm önce soruları kesin hâle getirir. Bir problem ikili dizgilerden oluşan bir küme olur ve bir algoritma, adımları kuşkusuz sayılabilen bir Turing makinesi olur. P sınıfı, bir makinenin polinom zamanda çözdüğü problemleri içerir. NP sınıfı, evet cevaplarının kısa ispatları olan ve bir makinenin bu ispatları polinom zamanda kontrol edebildiği problemleri içerir. Bir indirgeme bir problemi başka bir probleme dönüştürür. NP-tam problemler, indirgemeler açısından NP içindeki en zor problemlerdir. Bölüm, coNP ile ve açık kalan soruyla, yani P'nin NP'ye eşit olup olmadığı sorusuyla biter.

Bölüm 12, Boole formüllerinin sağlanabilirliğinin NP-tam olduğunu ispatlar ve bundan klik, alt küme toplamı ve Hamilton döngüsü problemlerinin NP-tam olduğunu türetir. Bu bölüm araçları hazırlar: sınıfları, indirgemeleri ve onların kurallarını.

`examples/D12/np` Go paketinde bir Turing makinesi çalıştırıcısı, doğrulayıcılar, indirgemeler ve klik araması vardır; testleri en çok altı köşeli bütün çizgeler üzerinde yapılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemi ikili dizgiler üzerinde bir karar problemi olarak ifade etmek ve örneklerinin iki kodlamasının ne zaman polinom olarak ilişkili olduğunu söylemek;
- tek şeritli bir Turing makinesi tanımlamak, onu elle çalıştırmak, adımlarını saymak ve P sınıfını tanımlamak;
- bir problem için bir doğrulayıcı ve bir sertifika yazmak, NP sınıfını tanımlamak ve P'nin NP'nin, NP'nin de EXP'nin alt kümesi olduğunu ispatlamak;
- polinom zamanlı indirgemeler kurmak, bunların her iki yönde doğruluğunu ispatlamak ve geçişkenliklerini kullanmak;
- NP-zor ve NP-tam problemleri tanımlamak ve P içinde olan bir NP-tam problemin P = NP sonucunu verdiğini ispatlamak;
- yalnızca evet ya da hayır cevabı veren bir yöntemle bir klik bulmak;
- coNP sınıfını tanımlamak ve P, NP ve coNP hakkında nelerin bilindiğini ve nelerin açık olduğunu söylemek.

## Ön koşullar

D1'den [[clique|klikler]] ve [[independent-set|bağımsız kümeler]] (@def:col-clique-independent), bir çizgenin [[complement-graph|tümleyeni]] (@def:complement-graph), [[vertex-cover|köşe örtüleri]] (@def:vertex-cover) ve [[hamiltonian-cycle|Hamilton döngüleri]] (@def:hamiltonian-cycle) gerekir. Bu ciltten kelime RAM (@def:amz-word-ram), alt küme toplamı için sözde polinom tablo (@def:dyp-pseudo-polynomial) ve polinom zamana örnek olarak Bölüm 6 ile 9 arasındaki algoritmalar gerekir.
