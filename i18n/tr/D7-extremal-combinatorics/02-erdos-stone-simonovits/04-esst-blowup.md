---
title: Şişirmeler bedavadır
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/04-esst-blowup.md
source_hash: "28d8773e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir şişirmede her köşenin yerine kendisinin $t$ kopyası konur. D3 beşgenin şişirmelerini kullandı (@prop:tur-blowup). Her hiperçizge için tanım şöyledir.

::: definition def:esst-blowup (Şişirme)
$\mathcal{H}$, köşeleri $1, \dots, h$ olan bir $k$-düzgün hiperçizge ve $t \ge 1$ olsun. $\mathcal{H}(t)$ [şişirme]{.idx}sinin köşe kümesi $V_1 \cup \dots \cup V_h$ kümesidir; burada $V_i$'ler $t$ elemanlı ayrık kümelerdir. $\mathcal{H}$'nin her $\{i_1, \dots, i_k\}$ ayrıtı için, her $j$ için $x_j \in V_{i_j}$ olan $t^k$ tane $\{x_1, \dots, x_k\}$ ayrıtının hepsini içerir ve başka ayrıtı yoktur.
:::

Demek ki $\mathcal{H}(t)$ hiperçizgesinin $ht$ köşesi ve $t^k e(\mathcal{H})$ ayrıtı vardır ve bu hiperçizge $\mathcal{H} = \mathcal{H}(1)$ hiperçizgesini içerir. $K_{r+1}$'in şişirmesi, daha önce gördüğümüz $K_{r+1}(t)$ çizgesidir. $k$ köşesi ve bir ayrıtı olan hiperçizgenin şişirmesi $K^{(k)}(t)$ hiperçizgesidir. $\mathcal{H}(t)$ hiperçizgesinin hiçbir ayrıtının aynı sınıfta iki köşesi yoktur.

@cor:esst-partite-zero, bir ayrıtın şişirmelerinin Turán yoğunluğunun, ayrıtın kendisininki gibi 0 olduğunu söyler. Sonraki teorem aynı şeyi her hiperçizge için söyler.

::: theorem thm:esst-blowup (Bir şişirmenin Turán yoğunluğu aynıdır)
$k \ge 2$ olsun, $\mathcal{H}$ en az bir ayrıtı olan bir $k$-düzgün hiperçizge olsun ve $t \ge 1$ olsun. O hâlde $\pi(\mathcal{H}(t)) = \pi(\mathcal{H})$ olur.
:::

İspatın planı şöyledir: $\mathcal{H}$'nin Turán yoğunluğunun üstünde $\mathcal{H}$'nin birçok kopyası vardır. Bunların köşe kümeleri, ayrıtları $h$ köşeli olan yoğun bir hiperçizge oluşturur. Bu hiperçizge $K^{(h)}(t)$ hiperçizgesini içerir. $K^{(h)}(t)$ hiperçizgesinin her ayrıtının üzerinde $\mathcal{H}$'nin bir kopyası durur, ama kopyalar sınıfları farklı sıralarda kullanabilir. Köşelerin rastgele bir boyaması, biz başlamadan önce bütün sıraları eşit yapar.

::: proof
$\mathcal{H}$ içermeyen her hiperçizge $\mathcal{H}(t)$ de içermez, çünkü $\mathcal{H}(t)$, $\mathcal{H}$'yi içerir. Demek ki $\pi(\mathcal{H}) \le \pi(\mathcal{H}(t))$ olur.

Öbür eşitsizlik için $\varepsilon > 0$ olsun ve $\mathcal{G}$, $n$ köşeli bir $V$ kümesi üzerinde en az $(\pi(\mathcal{H}) + \varepsilon) \binom{n}{k}$ ayrıtı olan bir $k$-düzgün hiperçizge olsun. $n$; $\mathcal{H}$, $t$ ve $\varepsilon$ cinsinden büyük olduğunda $\mathcal{G}$'nin $\mathcal{H}(t)$ hiperçizgesini içerdiğini gösterelim. Köşeler $1, \dots, h$ olmak üzere $h = v(\mathcal{H}) \ge k \ge 2$ olsun. @thm:esst-supersaturation gereğince, $\mathcal{H}$ ve $\varepsilon$'a bağlı öyle bir $\delta > 0$ vardır ki büyük $n$ için $\mathcal{G}$, $\mathcal{H}$'nin en az $\delta n^h$ kopyasını içerir. Her kopya için $\mathcal{H}$'den o kopyaya bir izomorfizmayı sabit tutalım. Bu, ayrıtları ayrıtlara gönderen birebir bir $f \colon \{1, \dots, h\} \to V$ dönüşümüdür.

*Bir boyama.* $V$'nin her köşesini $\{1, \dots, h\}$ içinden rastgele bir renkle, düzgün dağılımla ve bağımsız olarak boyayalım. Bir kopyanın her $i$ için $f(i)$ köşesinin rengi $i$ ise bu kopyaya *iyi* diyelim. Bir kopya $h^{-h}$ olasılıkla iyidir. Beklenen değerin doğrusallığı gereğince bir boyamada en az $\delta h^{-h} n^h$ iyi kopya vardır. Bu boyamayı sabit tutalım. İyi bir kopya, $X$ köşe kümesinden bellidir: $f(i)$ köşesi, $X$ içinde rengi $i$ olan biricik köşedir. Demek ki farklı iyi kopyaların köşe kümeleri farklıdır.

*Yoğun bir hiperçizge.* $\mathcal{X}$, $V$ üzerinde, ayrıtları iyi kopyaların köşe kümeleri olan $h$-düzgün hiperçizge olsun. En az $\delta h^{-h} n^h$ ayrıtı vardır. $k$ yerine $h$ alınarak uygulanan @cor:esst-partite-zero gereğince, büyük $n$ için $K^{(h)}(t)$ hiperçizgesini içerir. Sınıfları $W_1, \dots, W_h$ olsun.

*Her sınıfın tek bir rengi vardır.* $x, y \in W_1$ olsun ve $i \ge 2$ için $w_i \in W_i$ seçelim. $\{x, w_2, \dots, w_h\}$ ve $\{y, w_2, \dots, w_h\}$ kümelerinin her ikisi de $\mathcal{X}$'in ayrıtıdır, bu yüzden her birinde $h$ rengin hepsi bulunur. Demek ki $x$ ve $y$'nin her ikisinin de rengi, $w_2, \dots, w_h$ köşelerinde bulunmayan biricik renktir. Aynı argüman her sınıf için geçerlidir. Bir ayrıtın her sınıfta bir köşesi vardır, bu yüzden farklı sınıfların renkleri farklıdır. Sınıfları, $W_i$'nin rengi $i$ olacak şekilde numaralayalım.

*Şişirme.* $\{i_1, \dots, i_k\}$, $\mathcal{H}$'nin bir ayrıtı olsun ve her $j$ için $x_j \in W_{i_j}$ olsun. Öbür sınıfların her birinden bir köşe seçelim. Bu $h$ köşe $\mathcal{X}$'in bir ayrıtını oluşturur, bu yüzden $f(i_j) = x_j$ olan iyi bir kopyanın köşe kümesidir. Demek ki $\{x_1, \dots, x_k\}$, $\mathcal{G}$'nin bir ayrıtıdır. Bu bütün seçimler için geçerlidir, bu yüzden $\mathcal{G}$, $\mathcal{H}(t)$ hiperçizgesini içerir.

Demek ki bütün büyük $n$ için $\operatorname{ex}(n, \mathcal{H}(t)) < (\pi(\mathcal{H}) + \varepsilon) \binom{n}{k}$ ve $\pi(\mathcal{H}(t)) \le \pi(\mathcal{H}) + \varepsilon$ olur. $\varepsilon > 0$ herhangi bir sayı olduğundan $\pi(\mathcal{H}(t)) \le \pi(\mathcal{H})$ olur.
:::

@fig:esst-blowup üçgen için son adımı gösteriyor. Yoğun bir üçgenler kümesi $K^{(3)}(2)$ hiperçizgesini içerir ve bunun 8 üçlüsü $K_3(2)$ çizgesinin bütün ayrıtlarını örter.

::: figure fig:esst-blowup {fig=d7-esst-blowup width=1}
Üçgenler hiperçizgesinden $K_3(2)$ çizgesinin bir kopyası. (a) Renkleri 1, 2, 3 olan üç sınıf ve iyi bir üçgen. (b) Her sınıfta bir köşesi olan 8 üçlünün hepsi çizgenin üçgeniyse, farklı sınıflardan alınan 12 ikilinin hepsi ayrıttır. 8 üçgen birlikte sekizyüzlüyü oluşturur.
:::

::: pitfall pit:esst-blowup-exact (Bedava, birinci mertebede bedava demektir)
İki yoğunluk eşittir, ama ekstremal sayılar eşit değildir. $\operatorname{ex}(6, K_3) = 9$ ve $\operatorname{ex}(6, K_3(2)) = 13$ olur. Teorem, farkın $o(n^2)$ olduğunu söyler. @sec:esst-second-term, sekizyüzlü için farkın en az bir sabit çarpı $n^{3/2}$ olduğunu gösterir.
:::

## Erdős ve Stone'un teoremi

D3 sonraki teoremi ispatsız ifade etti (@thm:tur-erdos-stone). Şimdi bu teorem Turán teoreminden çıkar.

::: theorem thm:esst-erdos-stone (Erdős ve Stone)
$r \ge 1$, $t \ge 1$ ve $\varepsilon > 0$ olsun. $r$, $t$ ve $\varepsilon$'a bağlı öyle bir $n_0$ vardır ki $n \ge n_0$ köşeli ve en az $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ ayrıtlı her çizge $K_{r+1}(t)$ çizgesini içerir. Başka bir deyişle, $\pi(K_{r+1}(t)) = 1 - \frac{1}{r}$ olur.
:::

::: proof
@thm:tur-turan ve @prop:tur-edge-count gereğince $\operatorname{ex}(n, K_{r+1}) = t_r(n) \le (1 - \frac{1}{r}) \frac{n^2}{2}$ olur ve $r$, $n$'yi böldüğünde eşitlik vardır. $\binom{n}{2}$ ile bölelim ve $n$, $r$'nin katları boyunca ilerlesin. Bu, $\pi(K_{r+1}) = 1 - \frac{1}{r}$ verir. $K_{r+1}(t)$ çizgesi $K_{r+1}$'in şişirmesidir, bu yüzden $\pi(K_{r+1}(t)) = 1 - \frac{1}{r}$ eşitliği @thm:esst-blowup gereğince doğrudur. Demek ki büyük $n$ için şu geçerlidir:
$$ \operatorname{ex}(n, K_{r+1}(t)) \le \left( 1 - \frac{1}{r} + \frac{\varepsilon}{2} \right) \binom{n}{2} < \left( 1 - \frac{1}{r} + \varepsilon \right) \frac{n^2}{2} . $$
En az sağ taraf kadar ayrıtı olan bir çizge $K_{r+1}(t)$ çizgesini içerir.
:::

Bu teoreme **Erdős-Stone teoremi** (Erdős-Stone theorem) denir. İspat hiçbir düzenlilik lemması kullanmaz: kopyaları sayar ve $K^{(r+1)}(t)$ için olan sınırı uygular. Bölüm 5 düzenlilikle ikinci bir ispat verir.

Teorem, her çizge için birinci terimi belirler. $H$'nin en az bir ayrıtı olsun ve $\chi(H) = r + 1$ olsun. $T_r(n)$ Turán çizgesinin kromatik sayısı en çok $r$'dir, bu yüzden $H$'yi içermez. Öte yandan $H$, renk sınıfları parçaların içinde kalacak şekilde, $K_{r+1}(v(H))$ çizgesinin içindedir. Demek ki şu geçerlidir:
$$ \pi(H) = 1 - \frac{1}{\chi(H) - 1} . $$ {#eq:esst-chromatic}
Bu, D3'ün Erdős ve Stone'un teoreminden aynı yolla çıkardığı @thm:tur-erdos-simonovits ile verilen sonuçtur. Artık ispatı tamamlanmıştır. Buna sık sık Erdős-Stone-Simonovits teoremi denir.

::: example ex:esst-densities (Üç çizge)
1. 5-döngünün kromatik sayısı 3'tür, bu yüzden $\pi(C_5) = \frac{1}{2}$ olur. Beşgene, beş köşenin hepsine bağlanan yeni bir köşe eklenince elde edilen çizgenin kromatik sayısı 4, Turán yoğunluğu $\frac{2}{3}$'tür.
2. Sekizyüzlünün Turán yoğunluğu $\frac{1}{2}$'dir. 300 köşesi ve 30 000 ayrıtı olan $K_3(100)$ çizgesininki de öyledir.
3. Yirmiyüzlünün 12 köşesi ve 30 ayrıtı vardır. Komşuları bir 5-döngü oluşturan bir köşesi vardır, bu yüzden 3 renk yetmez. Dört renk yeter. Tepedeki köşeye 4 rengini, üstteki 5-döngüye 1, 2, 1, 2, 3 renklerini, alttaki 5-döngüye 3, 4, 3, 4, 2 renklerini ve en alttaki köşeye 1 rengini verin. Burada alttaki $i$ numaralı köşe, üstteki $i$ ve $i + 1$ numaralı köşelere komşudur; numaralar 5 modülüne göre sayılır. Demek ki kromatik sayı 4, Turán yoğunluğu $\frac{2}{3}$'tür.
:::

$k \ge 3$ olan hiperçizgeler için @eq:esst-chromatic gibi bir formül yoktur. Şişirme teoremi yine de Turán yoğunluklarını karşılaştırır: $\mathcal{H}'$ hiperçizgesinin bir şişirmesi $\mathcal{H}$'yi içeriyorsa $\pi(\mathcal{H}) \le \pi(\mathcal{H}')$ olur. Ama Turán teoreminin, başlangıç için gereken yoğunlukları veren bir benzeri bilinmiyor. @sec:esst-tetrahedron ne kadar çok şeyin çözülmemiş olduğunu gösterir.

::: check chk:esst-blowup
1. $\mathcal{H}$, 4 köşe üzerinde ayrıtları $123$ ve $124$ olan 3-düzgün hiperçizge ise $\mathcal{H}(3)$ hiperçizgesinin kaç köşesi ve kaç ayrıtı vardır?
2. @thm:esst-blowup için verilen ispat, $h$ sınıfın hepsinin farklı renklerde olduğunu nerede kullanır?
3. Bir küpün ayrıtlarına bir ayrıt daha, yani bir yüzün bir köşegeni eklenerek elde edilen $H$ çizgesi için $\pi(H)$ değerini bulun.
:::
