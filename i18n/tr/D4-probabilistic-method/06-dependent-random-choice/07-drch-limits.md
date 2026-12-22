---
title: "Sınırlar ve sonraki çalışmalar"
source: content/D4-probabilistic-method/06-dependent-random-choice/07-drch-limits.md
source_hash: "f27b39f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dejenere iki parçalı çizgeler

Alt çizgelerinin her birinin, derecesi en çok $r$ olan bir köşesi varsa bir çizge [[degenerate-graph|$r$-dejeneredir]] (@def:vcol-degenerate). Bir parçasının her köşesinin derecesi en çok $r$ olan iki parçalı bir çizge $r$-dejeneredir. $H'$ onun bir alt çizgesi olsun. $H'$'nün bu parçada bir köşesi varsa, o köşenin $H'$'deki derecesi en çok $r$'dir. Yoksa $H'$'nün ayrıtı yoktur. Karşıtı doğru değildir: merkezleri farklı parçalarda olan ayrık iki $K_{1,3}$ yıldızı 1-dejenere bir orman oluşturur.

Erdős 1967'de, her $r$-dejenere iki parçalı $H$ çizgesi için $\operatorname{ex}(n, H) = O(n^{2 - 1/r})$ olduğu sanısını ortaya koydu [@erdos1967]. @thm:drch-turan-bipartite bunu, bir parçanın köşelerinin derecesi en çok $r$ olduğunda ispatlar. Genel durum için Alon, Krivelevich ve Sudakov, $h$, $H$'nin köşe sayısı olmak üzere $\operatorname{ex}(n, H) \le h^{1/(2r)} n^{2 - 1/(4r)}$ olduğunu ispatlamak için bağımlı rastgele seçimi kullandı [@alonkrivelevichsudakov2003]. Fox ve Sudakov'un derlemesi $n > h^{10}$ için $\operatorname{ex}(n, H) < n^{2 - 1/(8r)}$ verir [@foxsudakov2011, Teorem 7.5]. $2 - 1/r$ üssü hâlâ açıktır.

Erdős ve Simonovits, döngüsü olan her iki parçalı $H$ çizgesi için $\operatorname{ex}(n, H)$'nin, $1 < \alpha < 2$ olan rasyonel bir $\alpha$ için $n^{\alpha}$ mertebesinde olduğu sanısını ortaya koydu. Yöntem yalnızca üst sınırlar verir; alt sınırlar, @sec:drch-turan kısmındaki norm çizgeleri gibi inşalar gerektirir.

## Dejenere çizgelerin Ramsey sayıları

Burr ve Erdős, $n$ köşeli her $r$-dejenere $H$ çizgesi için $r(H) \le c(r) \, n$ olduğu sanısını da ortaya koydu [@burrerdos1975]. Bu, @sec:drch-ramsey kısmındaki sınırlı derece sanısından daha güçlüdür, çünkü en büyük derecesi $\Delta$ olan bir çizge $\Delta$-dejeneredir. Kostochka ve Rödl ilk polinom sınırı, $r(H) \le c(r) \, n^2$'yi ispatladı. Kostochka ve Sudakov her sabit $\varepsilon > 0$ için $r(H) \le c(r, \varepsilon) \, n^{1 + \varepsilon}$ olduğunu ispatladı, Fox ve Sudakov da $r(H) \le 2^{c(r) \sqrt{\log n}} \, n$ sınırına ulaştı [@foxsudakov2011, Kısım 7.2].

Lee, Burr ve Erdős'ün sanısını 2017'de ispatladı [@lee2017]. İspatı, araçlarından biri olarak bağımlı rastgele seçimi kullanır. $Q_d$ küpü $d$-dejeneredir, dolayısıyla Lee teoremi $r(Q_d) \le c(d) \, 2^d$ verir. Ama $c(d)$, $d$ ile büyür, bu yüzden bu, @sec:drch-ramsey kısmındaki $r(Q_d) = O(2^d)$ sanısını ispatlamaz.

## Yöntemin durduğu yer

Lemma çok sayıda ayrıt gerektirir. $r = 2$ ve $n \ge 6$ olsun ve $d < \sqrt{n}$ olduğunu varsayalım. $t \ge 2$ için @eq:drch-condition koşulunun ilk terimi en çok $d^2/n < 1$'dir. $t = 1$ için ikinci terim en az $(n - 1)/2$'dir ve bu, $d$'den büyüktür. Demek ki koşul hiçbir $t$ için sağlanmaz ve lemma, $n^{3/2}/2$'den az ayrıtı olan çizgeler hakkında hiçbir şey söylemez.

$U$ kümesi de küçüktür. @thm:drch-lemma teoreminde $U$'nun büyüklüğü ile ortak komşuların $m$ sayısı aynı anda $n$'ye göre doğrusal olamaz. Kostochka ve Sudakov, $n$ köşeli, en az $n (n - 2)/4$ ayrıtlı ve büyüklüğü doğrusal olan her kümesinde $o(n)$ ortak komşusu olan bir ikili bulunan çizgeler verdi [@foxsudakov2011, Önerme 4.1]. Köşeleri, uzunluğu $\log_2 n$ olan ikili kelimelerdir ve iki kelime, yerlerin en çok yarısında farklı olduklarında komşudur.

Fox ve Sudakov'un derlemesinde [@foxsudakov2011] yöntemin daha birçok kullanımı vardır: Ramsey-Turán problemleri, toplamsal kombinatorikte toplam kümeleri ve hiperçizgeler için biçimler.

::: check chk:drch-limits
1. $C_6$'nın 2-dejenere olduğunu gösterin ve bu bölümün hangi teoreminin $\operatorname{ex}(n, C_6)$'yı sınırladığını söyleyin.
2. En büyük derecesi $\Delta$ olan bir çizgenin neden en küçük derecesi $\Delta$'dan büyük olan bir alt çizgesi yoktur?
3. @cor:drch-cube, $Q_6$ için hangi sınırı verir? Lee teoremi neden $r(Q_d) = O(2^d)$ olduğunu ispatlamaz?
:::
