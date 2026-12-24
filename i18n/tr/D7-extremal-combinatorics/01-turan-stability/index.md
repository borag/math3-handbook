---
title: Kararlılık ve ayrıtların silinmesi
source: content/D7-extremal-combinatorics/01-turan-stability/index.md
source_hash: "801532a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

10 köşeli ve üçgen içermeyen bir çizgenin en çok 25 ayrıtı vardır ve yalnız $K_{5,5}$ çizgesinin 25 ayrıtı vardır (@thm:tur-mantel). Üçgen içermeyen bir çizgenin ayrıtları bundan birkaç tane azsa bu çizge neye benzer? @fig:tstb-opening, $K_{5,5}$ çizgesini ve 20 ayrıtlı, üçgen içermeyen ikinci bir çizgeyi gösteriyor.

::: figure fig:tstb-opening {fig=d7-tstb-opening width=1}
(a) 25 ayrıtlı $K_{5,5}$. (b) Beşgenin, parçaları 2 büyüklüğünde olan şişirilmesi: bir 5-döngünün her köşesinin yerine komşu olmayan iki köşe konur. 20 ayrıtı vardır ve üçgen içermez. Dört kalın ayrıt, ardışık iki köşe çiftini birleştirir. Bu ayrıtlar silindiğinde içi dolu ve içi boş köşeler, iki parçalı bir çizgenin iki tarafı olur.
:::

İkinci çizge iki parçalı değildir ve hangi üç ayrıt silinirse silinsin iki parçalı olmadığını göreceğiz. Demek ki üçgen içermeyen bir çizge, olabilecek en büyük ayrıt sayısının yüzde 80'ine sahip olabilir ve yine de bütün iki parçalı çizgelerden birkaç yerde farklı olabilir. Bu durum 25 ayrıta kadar süremez: 10 köşeli ve üçgen içermeyen her çizge, 22 ya da daha fazla ayrıtı varsa iki parçalıdır.

Turán teoremi, $K_{r+1}$ içermeyen bir çizgenin en büyük ayrıt sayısını verir ve bu sayıya ulaşan biricik çizgeyi belirtir. Bu bölüm, bu maksimuma yakın çizgeleri iki taraftan inceler. Maksimumun üstünde bir $K_{r+1}$ bulunmak zorundadır, hatta bunlardan birçok tane vardır. Maksimumun altında ama ona yakın olduğunda, $K_{r+1}$ içermeyen bir çizge az sayıda silmeden sonra $r$-parçalı olur. Buna kararlılık denir. Kararlılık sonraki bölümlerde bir araçtır: o bölümler önce bir çizgenin en iyi çizgeye yakın olduğunu gösterir, sonra ispatı bitirmek için bu yapıyı kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\lfloor n^2/4 \rfloor + 1$ ayrıtlı bir çizgenin en az $\lfloor n/2 \rfloor$ üçgeni olduğunu ispatlamak;
- $s$ köşeli tam alt çizgelerin sayısını, Moon ve Moser eşitsizliğiyle, ayrıt sayısı cinsinden alttan sınırlamak;
- $K_{r+1}$ içermeyen bir çizge için, hiçbir derecenin daha küçük olmadığı $r$-parçalı bir çizge bulmak ve Turán teoremini bundan okumak;
- $K_{r+1}$ içermeyen ve $t_r(n) - t$ ayrıtlı bir çizgeyi en çok $t$ silmeyle $r$-parçalı yapmak;
- kararlılık teoremini, her $\varepsilon$ için açık bir $\delta$ ile ifade etmek ve ispatlamak;
- $K_{r+1}$ içermeyen ve en küçük derecesi büyük olan bir çizgenin $r$-parçalı olduğunu ispatlamak ve sınırın en iyi olduğunu gösteren çizgeleri vermek;
- üçgen içermeyen bir çizgeyi iki parçalı yapan silmelerin sayısını, her ayrıt sayısı için sınırlamak;
- bu kuruluşları bir program olarak çalıştırmak ve sınırları küçük çizgeler için kesin sayılarla karşılaştırmak.

## Ön koşullar

D3 Bölüm 8'den şunlara ihtiyacınız var: [[extremal-number|ekstremal sayılar]] (@def:tur-extremal-number), ayrıt sayısı $t_r(n)$ ile birlikte [[turan-graph|Turán çizgesi]] $T_r(n)$ (@def:tur-turan-graph, @prop:tur-edge-count) ve [[complete-multipartite-graph|tam çok parçalı çizgeler]] (@def:tur-complete-multipartite). Mantel ve Turán teoremleri (@thm:tur-mantel, @thm:tur-turan) başlangıç noktasıdır. D1'den şunlara ihtiyacınız var: el sıkışma lemması (@thm:handshake), [[bipartite-graph|iki parçalı çizgeler]] ve tek döngüler (@thm:bipartite-odd-cycle), [[chromatic-number|boyamalar]] ve her çizgenin, ayrıtlarının en az yarısını içeren iki parçalı bir alt çizgesi olduğu (@prop:large-cut). Cauchy ve Schwarz eşitsizliği (@thm:cauchy-schwarz) birkaç ispatta geçer.

Bu kitapta bütün çizgeler sonludur; ilmekleri ve katlı ayrıtları yoktur. $H$'ye izomorf bir alt çizgesi olmayan bir çizgeye *$H$ içermeyen* çizge denir; alt çizgenin üretilmiş olması gerekmez. Köşe kümesi $r$ tane ayrık bağımsız kümenin birleşimi olan bir çizgeye *$r$-parçalı* denir ve bu kümelerin bazıları boş olabilir.
