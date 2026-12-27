---
title: Hiperçizge kapsayıcıları
source: content/D7-extremal-combinatorics/12-hypergraph-containers/index.md
source_hash: "0bc774c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yedi kişilik bir toplantıda bazı ikililer el sıkışıyor, ama üçü de birbiriyle el sıkışan üç kişi yok. Kaç farklı el sıkışma düzeni mümkündür? Cevap $133\,501$'dir. On kişi için düzenlerin bir listesini yapmak artık umutsuzdur.

Bütün bu düzenleri elde tutmanın başka bir yolu vardır. Birkaç tane daha büyük çizge arayabiliriz; öyle ki üçgen içermeyen her çizge bunlardan birinin parçası olsun. @fig:hcon-opening bunu beş köşe için yapıyor; burada üç çizge yeterlidir.

::: figure fig:hcon-opening {fig=d7-hcon-opening width=1}
Köşelerin adları farkıyla, beş köşe üzerinde üçgen içermeyen 14 çizge vardır. Kalın çizgili üç çizge bunların hepsini içerir. Diğer 11 çizgenin her biri, kendisini içeren ilk kalın çizgenin satırında durur. Gri çizgiler, kalın çizgenin o çizge tarafından kullanılmayan ayrıtlarını gösterir.
:::

Büyük $n$ için, üçgen içermeyen ve diğerlerinin hepsini içeren bu kadar az sayıda çizge bulamayız. Ama daha büyük çizgelerin bazı üçgenler, $n^3$ ile karşılaştırıldığında yalnızca az sayıda üçgen, içermesine izin verirsek bulabiliriz. Bu daha büyük çizgelere kapsayıcı denir. Sayıları, içerdikleri çizgelerin sayısıyla karşılaştırıldığında çok küçüktür.

Bu bölüm, bu cildin kilometre taşı olan hiperçizge kapsayıcı teoremini ispatlar. Onu J. Balogh, R. Morris ve W. Samotij buldu; D. Saxton ve A. Thomason da buldu. Teorem, verilen bir alt çizgeyi içermeyen bütün çizgeler hakkındaki bir soruyu, kısa bir çizge listesi hakkındaki bir soruya dönüştürür. Onu böyle çizgeleri saymak, tipik bir tanesini betimlemek ve rastgele bir çizgenin içindeki en büyüklerini bulmak için kullanırız. Aynı teorem, $x + y = z$ denkleminin çözümünü içermeyen doğal sayı kümelerini de sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- D. Kleitman ve K. Winston'ın algoritmasını bir çizge üzerinde çalıştırmak ve bir bağımsız kümenin parmak izini ve kapsayıcısını yazmak;
- $n$ etiketli köşe üzerinde 4-döngü içermeyen en çok $2^{Cn^{3/2}}$ çizge olduğunu göstermek;
- kapsayıcı lemmasını bütün koşullarıyla ifade etmek ve tam olarak ispatlamak;
- bir çizgenin 2-yoğunluğunu hesaplamak ve onu kapsayıcı lemmasındaki sayıları seçmek için kullanmak;
- $H$ içermeyen $2^{\operatorname{ex}(n, H) + o(n^2)}$ çizge olduğunu ve üçgen içermeyen hemen hemen bütün çizgelerin iki parçalı olmaya yakın olduğunu göstermek;
- rastgele bir çizgenin $H$ içermeyen en büyük alt çizgesi üzerine Conlon ile Gowers'ın ve Schacht'ın teoremini ispatlamak;
- $[n]$ kümesinin toplamsız alt kümelerini $2^{o(n)}$ çarpanı farkıyla saymak.

## Ön koşullar

Bu ciltten [[turan-density]] ve [[supersaturation]] kavramlarına (@thm:esst-supersaturation) ve iki parçalı olmaktan uzak çizgeler üzerine bir lemmaya (@lem:tstb-far) ihtiyacınız vardır. D3'ten [[extremal-number|ekstremal sayılar]] (@def:tur-extremal-number) gerekir. D4'ten rastgele çizge $G(n, p)$ (@def:gnp-model), P1'den de Chernoff sınırı (@thm:chernoff-bound) gerekir. Ana teoremler için Bölüm 3-11'den hiçbir şey gerekmez.

Bütün çizgeler sonlu, basit ve etiketlidir: $[n] = \{1, \dots, n\}$ üzerindeki iki çizge yalnızca aynı ayrıtlara sahipse eşittir. Bir çizgenin, üretilmiş olsun ya da olmasın, $H$'ye izomorf hiçbir alt çizgesi yoksa bu çizgeye $H$ içermeyen çizge denir. $H$'nin $G$ içindeki bir *kopyası*, $G$'nin $H$'ye izomorf olan bir alt çizgesidir. Köşe ve ayrıt sayıları için $v(G)$ ve $e(G)$, $U$ köşe kümesinin ürettiği alt çizge için $G[U]$ yazarız. $\log$ fonksiyonu doğal logaritmadır.
