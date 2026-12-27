---
title: Simons konisi ve Bernstein problemi
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/index.md
source_hash: "f8c4464c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içinde en küçük alanlı bir yüzeyin köşesi de sivri ucu da yoktur. $\mathbb{R}^8$ içinde bu yanlıştır ve ilk örnek, üç boyutlu iki kürenin çarpımı üzerindeki bir konidir. @fig:scon-opening soruyu böyle üç koni için gösteriyor. Koninin simetrisini taşıyan her yüzey bir çeyrek düzlemde bir eğridir ve koni köşegendir. Aynı noktadan bir eksene giden başka bir eğri daha ucuz olabilir mi?

::: figure fig:scon-opening {fig=n20-scon-opening width=0.95}
Çeyrek düzlemde $(uv)^k$ ağırlığıyla eğriler. $(1, 1)$ noktasından $0$'a giden doğru parçası konidir. Öbür eğri, eksende biten, dengede bir yüzeydir. (a) $k = 1$: köşegenden daha ucuzdur. (b) $k = 2$: $0.00003$ kadar daha ucuzdur. (c) $k = 3$: hesaplamada, eksenden başlayan dengedeki eğri köşegenle karşılaşmaz. @prop:scon-curves gereğince köşegen en ucuzdur.
:::

Bu bölüm cildin ana teoremini ispatlar: $\mathbb{R}^n$ içinde en küçük çevreli bir kümenin sınırı $n \le 7$ için pürüzsüzdür ve daha büyük $n$ için tekil kümesinin boyutu en çok $n - 8$'dir. Bölüm, $8$ sayısının doğru sayı olduğunu da ispatlar. İkinci bir soru aynı cevabı alır: $\mathbb{R}^m$'nin tamamında tanımlı olan ve grafiği minimal yüzey olan bir fonksiyon $m \le 7$ için afindir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- simetrisi olan bir yüzeyin alanını ağırlıklı bir uzunluk olarak hesaplamak;
- alanın ikinci varyasyonunu hesaplamak ve bir minimal hiperyüzeyin kararlılığını test etmek;
- Simons özdeşliğini türetmek ve örnekler üzerinde kontrol etmek;
- $\mathbb{R}^n$ içindeki kararlı bir minimal koninin $3 \le n \le 7$ için bir hiperdüzlem olduğunu göstermek;
- çevreyi en küçükleyen kümeler için düzgünlük teoremini Bölüm 11'in teoremlerinden ispatlamak;
- bir kümenin en küçük çevreli olduğunu, diverjansının belli bir işareti olan bir vektör alanıyla ispatlamak;
- Bernstein teoremini en çok $7$ olan boyutlarda, Moser teoremini ise bütün boyutlarda ispatlamak;
- daha yeni sonuçlardan hangilerinin yayımlanmış, hangilerinin iddia olduğunu söylemek;
- ağırlıklı uzunluğu en küçük olan eğrileri ve ikinci varyasyonun birinci özdeğerini hesaplamak.

## Ön koşullar

G4'ten: vektör alanlarının akışları ve manifoldlar üzerinde Stokes teoremi (@thm:stk-stokes). N11'den: minimal yüzey denklemi (@def:eql-minimal-surface) ve sınırlı ölçülebilir katsayılı denklemler için Liouville teoremi (@cor:edg-liouville).

Bölüm 3'ten: alan formülü (@thm:arco-area). Bölüm 6'dan: çevre (@def:fper-perimeter), Gauss-Green formülü (@eq:fper-normal) ve sınırı pürüzsüz olan bir kümenin çevresi (@prop:fper-lipschitz).

Bölüm 11'den: çevreyi en küçükleyen kümeler ve tekil kümeleri (@def:mnsr-minimizer, @cor:mnsr-reduced-regular), limit olarak koniler (@thm:mnsr-cones, @cor:mnsr-regular-cone), doğrularla çarpımlar (@lem:mnsr-product), boyut indirgemesi (@thm:mnsr-dimension-reduction), düşük boyutlarda koniler (@prop:mnsr-cones-low) ve grafikler (@thm:mnsr-graph-minimizes). Kısım 12.5 ayrıca @thm:mnsr-epsilon sonucunu anar ve iki alıştırma @prop:mnsr-density ile @thm:mnsr-lipschitz-smooth sonuçlarını kullanır.

“Kısım 12.3” ve benzerleri bu bölüme gönderme yapar. $n$ her zaman uzayın boyutudur, dolayısıyla bir hiperyüzeyin boyutu $n - 1$'dir. Ortalama eğrilik $H$, asli eğriliklerin *toplamıdır*. $\mathbb{R}^n$'nin birim yuvarının hacmi $\omega_n$'dir ve $S^k$, $\mathbb{R}^{k+1}$'in birim küresidir. $E$'nin bir $W$ açık kümesindeki çevresi $P(E; W)$'dir.
