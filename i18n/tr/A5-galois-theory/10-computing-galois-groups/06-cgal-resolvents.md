---
title: Rezolventler
source: content/A5-galois-theory/10-computing-galois-groups/06-cgal-resolvents.md
source_hash: "5ea5e716"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diskriminantın karekökü ve kübik rezolvent, tek bir fikrin iki örneğidir. Köklerin bir polinom ifadesini alın ve grubun onu sabit bırakıp bırakmadığına bakın. Bu kısım fikri genel olarak ifade eder ve beşinci dereceden polinomlarda kullanır.

$F \in K[x_1, \dots, x_n]$ ve $\tau \in S_n$ için, $F(x_{\tau(1)}, \dots, x_{\tau(n)})$ polinomunu $\tau F$ ile gösterelim. $F$'nin sabitleyeni, $\tau F = F$ olan $\tau$'lardan oluşan $H$ alt grubudur. $h \in H$ için $\tau' = \tau h$ ise $\tau' F = \tau F$ olur, yani $\tau F$ yalnızca $\tau H$ yan kümesine bağlıdır.

::: definition def:cgal-resolvent (Rezolvent polinomu)
$f \in K[x]$, kökleri $\alpha_1, \dots, \alpha_n$ olan $n$. dereceden ayrılabilir bir polinom olsun. $F \in K[x_1, \dots, x_n]$ polinomunun $S_n$ içindeki sabitleyeni $H$ olsun ve $\tau_1H, \dots, \tau_mH$, $H$'nin yan kümeleri olsun. $f$'nin $F$ için **rezolvent polinomu** (resolvent polynomial) şudur:
$$ R_F(y) = \prod_{k=1}^m \big(y - (\tau_kF)(\alpha_1, \dots, \alpha_n)\big) , $$
derecesi $m = [S_n : H]$'dir.
:::

::: lean def:cgal-resolvent
:::

Her $\sigma \in S_n$, $\tau_kH$ yan kümelerini soldan çarpmayla permüte eder. Bu yüzden $R_F$'nin katsayıları $\alpha_i$'lerin simetrik polinomlarıdır ve @cor:splf-symmetric-roots gereğince $K$ içindedir. $F = \delta = \prod_{i<j}(x_i - x_j)$ için sabitleyen $A_n$'dir, yan kümeler $\pm\delta$ verir ve $R_F = y^2 - \delta^2$ olur. Bu, monik $f$ için $y^2 - \Delta$'dır. $F = x_1x_2 + x_3x_4$ için sabitleyen, @sec:cgal-quartics içindeki $D_4$'tür ve $R_F$ kübik rezolventtir.

::: proposition prop:cgal-resolvent-root (Bir rezolventin rasyonel kökü ne söyler) {lean="none: the statement needs the action of the group of f on the roots in a fixed order, and the proof is left to a later pass"}
@def:cgal-resolvent içinde $G \leq S_n$, $f$'nin grubu olsun ve $\sigma(\alpha_i) = \alpha_{\sigma(i)}$ ile etki etsin.

1. Bir $\tau \in S_n$ için $G \subseteq \tau H\tau^{-1}$ ise $(\tau F)(\alpha)$, $R_F$'nin $K$ içindeki bir köküdür.
2. $R_F$'nin $K$ içinde $(\tau F)(\alpha)$ biçiminde bir kökü varsa ve bu kök basit bir kökse $G \subseteq \tau H\tau^{-1}$ olur.
:::

::: proof
$\sigma \in G$ için, $\sigma$'yı $(\tau F)(\alpha) = F(\alpha_{\tau(1)}, \dots, \alpha_{\tau(n)})$ ifadesine uygulamak $F(\alpha_{\sigma\tau(1)}, \dots, \alpha_{\sigma\tau(n)}) = (\sigma\tau F)(\alpha)$ verir.

1. $h \in H$ olmak üzere $\sigma = \tau h\tau^{-1}$ ise $\sigma\tau = \tau h$, $\tau H$ içindedir ve $\sigma$, $(\tau F)(\alpha)$'yı sabit bırakır. Yani $G$ onu sabit bırakır ve @thm:ftgt-galois-equiv gereğince o, $K$ içindedir.
2. $c = (\tau F)(\alpha) \in K$ olsun. Her $\sigma \in G$, $c$'yi sabit bırakır, dolayısıyla $(\sigma\tau F)(\alpha) = c$ olur. Bu, $\sigma\tau H$ yan kümesine ait olan $R_F$ köküdür. $c$ basit bir kök olduğundan onu yalnızca bir yan küme verir. Böylece $\sigma\tau H = \tau H$ ve $\tau^{-1}\sigma\tau \in H$ olur.
:::

İkinci madde basit bir kök ister. $R_F$'nin katlı bir kökü varsa kökler değiştirilir: $\beta_i$'ler birbirinden farklı olacak biçimde bir $T \in K[x]$ için $\beta_i = T(\alpha_i)$ alın. O zaman $\sigma \in G$ için $\sigma(\beta_i) = \beta_{\sigma(i)}$ olur, dolayısıyla önerme $\beta_i$'ler için de geçerlidir. Uygulamada rastgele bir $T$, yeni rezolventi ayrılabilir yapar.

## Beşinci dereceden polinomlar ve mertebesi 20 olan grup

Beşinci dereceden bir polinomun köklerini $\mathbb{Z}/5$ ile numaralandırın: $\alpha_0, \dots, \alpha_4$. Bölüm 8, $a \neq 0$ olmak üzere $\mathbb{Z}/5$'in $k \mapsto ak + b$ dönüşümlerinden oluşan $F_{20}$ grubuyla, $x^5 - 2$'nin grubu olarak tanışmıştı (@prop:kumm-x5-minus-2). Bu grup çözülebilirdir: $k \mapsto k + b$ ötelemeleri, bölüm grubu $(\mathbb{Z}/5)^\times \cong C_4$ olan normal bir $C_5$ alt grubu oluşturur. $k \mapsto \pm k + b$ dönüşümlerinden oluşan $D_5$ alt grubunun mertebesi 10'dur.

::: proposition prop:cgal-quintic-f20 (Beşinci dereceden çözülebilir geçişli gruplar) {lean="none: the statement needs the transitive subgroups of S_5 and Galois's criterion in both directions, which are not in Mathlib"}
$S_5$'in $A_5$ ve $S_5$ dışındaki geçişli bir alt grubu, $F_{20}$'nin bir eşleniğinin içinde yer alır. Özellikle, karakteristiği 0 olan bir cisim üzerinde indirgenemez beşinci dereceden bir polinom, ancak ve ancak grubu $F_{20}$'nin bir eşleniğinin içinde yer alıyorsa köklerle çözülebilir.
:::

::: proof
$G$ geçişli olsun. O zaman 5, $\lvert G\rvert$'yi böler, dolayısıyla $G$, bir 5-devir tarafından üretilen, mertebesi 5 olan bir $P$ alt grubu içerir. Önce $P$'nin $G$ içinde normal olduğunu varsayalım. Kökleri, $P$ grubu $k \mapsto k + 1$ ile üretilecek biçimde yeniden numaralandırın. $\sigma \in G$ için $\sigma P\sigma^{-1} = P$ olduğundan, bir $a \neq 0$ için $\sigma(k + 1) = \sigma(k) + a$ olur. Yani $\sigma(k) = ak + \sigma(0)$ ve $\sigma \in F_{20}$ olur.

Şimdi $P$'nin normal olmadığını varsayalım. $G$'nin Sylow 5-alt gruplarının sayısı $\lvert G\rvert / 5$'i böler, o da 24'ü böler ve bu sayı 5 modülünde 1'dir (@thm:syl-third). Dolayısıyla bu sayı 6'dır ve $6 \cdot 5$, $\lvert G\rvert$'yi böler. O zaman $\lvert G\rvert$ 30, 60 ya da 120'dir. $S_5$'in indeksi 2 olan alt grubu $A_5$'tir (@cor:alt-normal-sn); bütün grup ise $S_5$'tir. Mertebesi 30 olan bir $G$ alt grubunun 4 yan kümesi olurdu ve $S_5$'in bunlar üzerindeki etkisi $S_4$'e bir homomorfizma verirdi. Bunun çekirdeği $G$ içindedir ve mertebesi en az $120/24 = 5$'tir. Bu durumda çekirdek, $S_5$'in $1$, $A_5$ ve $S_5$ dışında normal bir alt grubu olurdu ve bu @cor:alt-normal-sn ile çelişir. 3 yan küme ve $S_3$ ile aynı argüman, $S_5$'in mertebesi 40 olan bir alt grubu olmadığını gösterir.

Son iddia için: $A_5$ basittir ve değişmeli değildir (@thm:alt-a5-simple), dolayısıyla $A_5$ ve $S_5$ çözülebilir değildir. Çözülebilir $F_{20}$'nin alt grupları çözülebilirdir. Galois ölçütü (@thm:kumm-criterion) ispatı tamamlar.
:::

Bir rezolvent $F_{20}$'yi saptar. Şunları tanımlayalım:
$$ s_1 = \sum_{k \in \mathbb{Z}/5} x_kx_{k+1}, \qquad s_2 = \sum_{k \in \mathbb{Z}/5} x_kx_{k+2}, \qquad F = (s_1 - s_2)^2 . $$
$a = \pm 1$ olan bir $k \mapsto ak + b$ dönüşümü, uzaklığı 1 olan çiftleri korur, dolayısıyla $s_1$ ve $s_2$'yi sabit bırakır. $a = \pm 2$ ile uzaklık 1 ve uzaklık 2 yer değiştirir, dolayısıyla $s_1$ ve $s_2$ yer değiştirir. Böylece $F_{20}$, $F$'yi sabit bırakır. O zaman $F$'nin sabitleyeni $F_{20}$ ya da $S_5$'tir, çünkü bu ikisinin arasında, ikisinden de farklı bir alt grup yoktur. Böyle bir alt grubun mertebesi 40 ya da 60 olurdu. Yukarıdaki ispat 40'ı dışarıda bırakır, mertebesi 60 olan tek alt grup ise $A_5$'tir ve $A_5$, $k \mapsto 2k$ 4-devrini içermez. Ayrıca $F$ simetrik değildir: $(1, 2, 3, 0, 0)$ noktasında $25$, $(1, 0, 3, 2, 0)$ noktasında $1$ değerini alır. Demek ki sabitleyen $F_{20}$'dir ve $R_F$'nin derecesi 6'dır.

::: proposition prop:cgal-sextic-resolvent (Beşinci dereceden bir polinomun altıncı dereceden rezolventi) {lean="none: the statement rests on the transitive subgroups of S_5 and on Galois's criterion in both directions, which are not in Mathlib"}
$f \in K[x]$, karakteristiği 0 olan bir cisim üzerinde indirgenemez beşinci dereceden bir polinom olsun ve $R_F$, yukarıdaki $F$ için onun rezolventi, yani *altıncı dereceden rezolvent* olsun. $f$ köklerle çözülebilirse $R_F$'nin $K$ içinde bir kökü vardır. $R_F$'nin $K$ içinde basit bir kökü varsa $f$ köklerle çözülebilirdir.
:::

::: proof
@prop:cgal-quintic-f20 önermesini, $H = F_{20}$ için @prop:cgal-resolvent-root önermesinin iki maddesiyle birleştirin.
:::

::: example ex:cgal-sextic-four (Beşinci dereceden dört polinom)
$F$'nin katsayıları tam sayı ve $f$, $\mathbb{Z}[x]$ içinde monik olduğundan $R_F$'nin katsayıları tam sayıdır. Tablo bunları köklerden 80 basamak duyarlılıkla hesaplar ve yuvarlar.

| $f$ | $\Delta(f)$ | $R_F$ | grup |
| --- | --- | --- | --- |
| $x^5 - 2$ | $2^4 \cdot 5^5$ | $y(y^5 - 51200000)$ | $F_{20}$ |
| $x^5 - 5x + 12$ | $8000^2$ | $(y - 100)\,g(y)$ | $D_5$ |
| $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ | $121^2$ | $y\,h(y)$ | $C_5$ |
| $x^5 - 4x + 2$ | $-2^4 \cdot 13259$ | indirgenemez | $S_5$ |

Burada $g$ ve $h$, $100$ ve $0$ köklerini içermeyen beşinci dereceden polinomlardır. $x^5 - 4x + 2$ için şu bulunur:
$$ R_F = y^6 + 160y^5 + 14080y^4 + 573440y^3 + 11468800y^2 + 59949056y + 419430400 , $$
bunun rasyonel kökü yoktur, dolayısıyla $x^5 - 4x + 2$ köklerle çözülemez.
:::

Ortadaki satırlarda diskriminant bir karedir, dolayısıyla $G$, $F_{20} \cap A_5$'in bir eşleniğinin içinde yer alır. Bu grup, dihedral grup $D_5$'tir. Geçişli alt grupları $D_5$ ve $C_5$'tir. $x^5 - 5x + 12$ için 3 modülündeki örüntü $1\,2\,2$'dir, dolayısıyla $G$ mertebesi 2 olan bir eleman içerir ve $G = D_5$ olur. Son polinomun bir kökü $2\cos(2\pi/11)$'dir ve parçalanma cismi, $\mathbb{Q}(\zeta_{11})$'in derecesi 5 olan gerçek alt cismidir. Dolayısıyla grubu $C_5$'tir ve örüntüleri yalnızca $1^5$ ve $5$'tir.

Yöntem genelleştirilebilir. Stauduhar yöntemi, $S_n$'nin geçişli alt gruplarının kafesinde aşağı doğru ilerler. Her adımda bir maksimal alt grup için bir rezolvent hesaplar ve bu rezolventin bir kökü olup olmadığını test eder; bunu yaparken $f$'nin köklerini yüksek duyarlılıkla bilir. Bilgisayar cebiri sistemleri bu yöntemin geliştirilmiş biçimlerini Dedekind teoremiyle birlikte kullanır.

::: check chk:cgal-resolvents
1. $F = x_1 + x_2$ polinomunun sabitleyeni $S_4$'ün hangi alt grubudur ve $R_F$'nin derecesi kaçtır?
2. $f$ indirgenemez dördüncü dereceden bir polinomsa, 1. maddedeki $R_F$'nin basit bir rasyonel kökü olabilir mi?
3. $F_{20} \cap A_5$ neden $D_5$'e eşittir?
:::
