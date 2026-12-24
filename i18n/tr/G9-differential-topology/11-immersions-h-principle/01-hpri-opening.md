---
title: İçi dışına çevrilen bir küre
source: content/G9-differential-topology/11-immersions-h-principle/01-hpri-opening.md
source_hash: "78396fc3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemdeki kapalı bir eğri, sol tarafı sağ tarafı olacak şekilde ters yüz edilebilir mi? Uzaydaki bir kürenin içi dışına çevrilebilir mi? Bu kısım, soruların ne anlama geldiğini ve ilk denemelerin neden başarısız olduğunu anlatır.

## Oyunun kuralları

Periyodu $1$ olan bir $c \colon \mathbb{R} \to \mathbb{R}^2$ eğrisine, bütün $s$ değerleri için $c'(s) \neq 0$ ise *regüler* denir. Eğriyi, $s$ ve $t$'ye pürüzsüz biçimde bağlı olan regüler $c_t$ eğrileri boyunca hareket ettiririz. Eğri kendini kesebilir ama $s$'ye göre türev hiçbir zaman $0$ olmaz. Bu kural bir köşeyi dışlar, bir noktaya büzülen bir ilmeği de dışlar.

Bir yüzey için kural, bir boyut fazlasıyla aynıdır. $S^2 \subset \mathbb{R}^3$ küresini pürüzsüz $f_t \colon S^2 \to \mathbb{R}^3$ dönüşümleri boyunca hareket ettiririz. İki tabaka birbirinin içinden geçebilir ama her $d(f_t)_x$ diferansiyeli birebirdir. Başka bir deyişle, her $f_t$ bir [[immersion|daldırma]]dır. $d(f_t)_x$ diferansiyelinin birebir olmadığı bir $x$ noktasına $f_t$'nin bir *kırışığı* denir. Bir kırışıkta yüzeyin, dönüşümden gelen bir teğet düzlemi yoktur.

$S^2$'nin dış tarafını kırmızıya boyayalım. Boya nasıl hareket eder? $(u, v)$, $T_xS^2$'nin bir pozitif tabanı olsun; bu, $\det(x, u, v) > 0$ demektir. Bir $f$ daldırması için şu vektör, pozitif tabanın seçimine bağlı değildir:
$$ \nu_f(x) = \frac{df_x(u) \times df_x(v)}{|df_x(u) \times df_x(v)|} $$ {#eq:hpri-normal}
Bu vektör, yüzeyin $f(x)$ noktasındaki bir birim normal vektörüdür ve $f$'ye ve onun birinci türevlerine sürekli biçimde bağlıdır. İçerme dönüşümü için $\nu(x) = x$ olur. Demek ki $\nu_f$ bütün hareket boyunca kırmızı tarafı gösterir.

$f(x) = -x$ dönüşümü için $\nu_f(x) = (-u) \times (-v) / |u \times v| = x$ olur. Bu vektör $-x$ noktasında durur ve orada kürenin merkezini gösterir. Demek ki kırmızı taraf şimdi içeridedir. *Kürenin içini dışına çevirmek*, $x \mapsto x$ dönüşümünden $x \mapsto -x$ dönüşümüne daldırmalar boyunca gitmek demektir.

## İki deneme

::: example ex:hpri-flat (Yarıları birbirinin içinden geçirmek)
Birim çemberi alın ve düşey yönü sıkıştırın:
$$ c_t(s) = \bigl( \cos 2\pi s, \ (1 - 2t) \sin 2\pi s \bigr), \qquad 0 \leq t \leq 1 . $$
$c_1$ eğrisi, ters yönde dolaşılan çemberdir. Ama $c_{1/2}$ bir doğru parçası üzerinde gidip gelir ve $s = 0$ ile $s = 1/2$ için $c_{1/2}'(s) = 0$ olur. @fig:hpri-opening içindeki (a) paneli regüler bir çeşidi gösterir. İki parça birbirinin içinden geçer ama geriye iki ilmek kalır ve bunların noktalara büzülmesi gerekir.

$f_t(x, y, z) = (x, y, (1 - 2t) z)$ dönüşümü aynı şeyi küreye yapar. Sonunda $(x, y, -z)$ yansıması elde edilir; bunda da kırmızı taraf içeridedir. $t = 1/2$ anında küre bir diskin üzerine dümdüz katlanmıştır. Ekvatorun bir noktasında düşey $(0, 0, 1)$ vektörü küreye teğettir ve $\mathbf{0}$'a gider. Demek ki bütün ekvator bir kırışıktır. (b) paneli küre için regüler çeşidi gösterir: yarılar birbirinin içinden geçmiştir ve ekvatorun çevresini dar bir ilmek dolanır.

$f_t(x) = (1 - 2t) x$ dönüşümü daha kötüdür. Sonunda $-x$ elde edilir ama $t = 1/2$ anında bütün küre bir noktadır.
:::

Çember için başka hiçbir deneme daha iyi değildir. Regüler bir kapalı eğrinin teğeti, tam sayıda tam dönüş yapar ve bu sayı hareket sırasında sıçrayamaz. Bu sayı çember için $1$, ters yönde dolaşılan çember için $-1$'dir. @sec:hpri-regular bunu ispatlar, tek engelin bu sayı olduğunu da ispatlar.

Küre için benzer bir sayı vardır ama bu sayı $x \mapsto -x$ altında değişmez. 1959'da Smale, $S^2$'nin $\mathbb{R}^3$ içindeki bütün daldırmalarının birbirine hareket ettirilebileceğini ispatladı [@smale1959]. Demek ki kürenin içi dışına *çevrilebilir*. İspat hiçbir resim vermiyordu ve insanların aşamaları çizebilmesi yıllar aldı.

## Bu bölümün fikri

$f_t(x) = (1 - 2t) x$ dönüşümüne yeniden bakın. Dönüşümün kendisi $t = 1/2$ anında kötüdür. Ama her $x$ ile birlikte bir düzlem ve bu düzlemin üzerine örten, birebir bir $A_t(x) \colon T_xS^2 \to \mathbb{R}^3$ doğrusal dönüşümü de taşıdığımızı varsayalım. Başlangıçta $A_0(x)$ içerme dönüşümüdür, sonda ise $-1$'dir. Bu ikisinin arasında $T_xS^2$'yi, $x$ vektörünün belirlediği eksen etrafında $\pi t$ açısıyla döndürebiliriz. Bu, her anda birebirdir. Demek ki dönüşüm ve düzlemler birbirinden bağımsız hareket edebiliyorsa hiçbir engel yoktur. Böyle bir ikiliye biçimsel daldırma deriz.

Sonra düzlemleri yüzeye teğet hâle getirmemiz gerekir. Bu, *oluklama* ile yapılır: yüzeye hızlı ve küçük dalgalar eklenir ve dalgaların eğimleri, yüzey verilen düzlemleri ortalamada izleyecek şekilde seçilir. Ana sonuç olan @thm:hpri-ample, izin verilen türevlerin kümesi belirli bir dışbükeylik özelliğine sahipse bunun her zaman işe yaradığını söyler. Hedefin boyutu kaynağın boyutundan büyük olduğu anda bu özellik daldırmalar için sağlanır.

Düzlemdeki kapalı eğriler için de hedefin boyutu daha büyüktür. Demek ki teorem onlar için de geçerlidir ve dönme sayısı, hangi biçimsel daldırmaların birbirine hareket ettirilebileceğini kesin olarak söyler.

::: pitfall pit:hpri-smooth-crease (Pürüzsüz bir ailenin kırışığı olabilir)
@ex:hpri-flat içinde her $f_t$ pürüzsüz bir dönüşümdür ve aile $t$'ye göre pürüzsüzdür. Dönüşümlerin pürüzsüzlüğü bir kırışığı dışlamaz. Koşul, her $x$ ve her $t$ için diferansiyelin rankı üzerinedir.
:::

::: check chk:hpri-opening
1. $f(x, y, z) = (x, y, -z)$ yansıması için @eq:hpri-normal ile verilen vektörün kuzey kutbunda kürenin içini gösterdiğini gösterin.
2. $0 \leq t \leq 1$ olmak üzere $c_t(s) = (\cos 2\pi s, \sin 2\pi s) + t (\cos 4\pi s, \sin 4\pi s)$ eğrisi veriliyor. Eğri hangi $t$ için regüler değildir?
3. “Her $f_t$ birebirdir” kuralı bu bölümün sorusu için neden fazla güçlüdür? Gömmeler boyunca bir hareket sırasında gömülü bir kürenin dış tarafına ne olur?
:::
