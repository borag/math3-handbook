---
title: Değişmez alt uzaylar
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/03-inv-invariant.md
source_hash: "dd291c40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra $T$, $V$ üzerinde bir operatördür: $V$'den $V$'ye bir doğrusal dönüşüm. Bir özvektör, $T$'nin kendi içine gönderdiği bir doğru gerer. Bu kısım, bu özelliğe sahip bütün alt uzayları inceler.

::: definition def:inv-invariant-subspace (Değişmez alt uzay)
$V$'nin bir $U$ alt uzayı için, $U$ içindeki her $u$ için $Tu$ da $U$ içindeyse $U$'ya $T$'nin bir **değişmez alt uzay**ı (invariant subspace) denir ya da $U$'nun $T$ altında değişmez olduğu söylenir.
:::

::: lean def:inv-invariant-subspace
:::

::: example ex:inv-first-invariant (İlk örnekler)
1. $\{0\}$ ve $V$ alt uzayları her operatör altında değişmezdir.
2. $\ker T$ çekirdeği değişmezdir: $u \in \ker T$ için $Tu = 0$ da $\ker T$ içindedir.
3. $\operatorname{im} T$ görüntüsü değişmezdir: $u$ ne olursa olsun her $Tu$, $\operatorname{im} T$ içindedir.
4. Her $E_\lambda$ özuzayı değişmezdir: $u \in E_\lambda$ için $Tu = \lambda u$ da $E_\lambda$ içindedir.
5. Açılış örneğinde $z = 0$ düzlemi $A$ altında değişmezdir, $e_3$'ün doğrusu ise değişmez değildir.
:::

$U = \operatorname{span}(u_1, \dots, u_m)$ alt uzayının değişmez olduğunu göstermek için her $Tu_i$'nin $U$ içinde olduğunu göstermek yeterlidir. O zaman $T(c_1 u_1 + \dots + c_m u_m) = c_1 Tu_1 + \dots + c_m Tu_m$ de $U$ içindedir.

::: proposition prop:inv-eigen-line (Değişmez doğrular)
$v \neq 0$ olsun. $\operatorname{span}(v)$ doğrusu, ancak ve ancak $v$, $T$'nin bir özvektörü olduğunda $T$ altında değişmezdir.
:::

::: proof
Doğru, ancak ve ancak $Tv$, $\operatorname{span}(v)$ içinde olduğunda, yani bir $\lambda$ skaleri için $Tv = \lambda v$ olduğunda değişmezdir.
:::

::: lean prop:inv-eigen-line
:::

Özvektör olmayan bir $v$ vektörü kendi doğrusundan çıkar. O zaman $v$'yi içeren her değişmez alt uzay $Tv$'yi, sonra $T^2 v$'yi içerir ve bu böyle devam eder. Sıradaki önerme bu özellikteki en küçük alt uzayı bulur.

::: proposition prop:inv-smallest-invariant (Bir vektörün değişmez alt uzayı) {lean="none: this library has not stated it yet: the proof needs the first index d of a linear dependence among the vectors T to the j of v"}
$V$ sonlu boyutlu olsun, $v \neq 0$ olsun ve $d$, $T^d v$'nin $\operatorname{span}(v, Tv, \dots, T^{d-1} v)$ içinde olduğu ilk indeks olsun. O zaman $U = \operatorname{span}(v, Tv, \dots, T^{d-1} v)$, $T$ altında değişmezdir, boyutu $d$'dir ve $T$'nin $v$'yi içeren her değişmez alt uzayının içinde yer alır.
:::

::: proof
$d$ indeksi vardır, çünkü $V$ içinde $\dim V$'den uzun bağımsız bir liste yoktur. $d$'nin seçimi gereğince $v, \dots, T^{d-1} v$ vektörleri doğrusal bağımsızdır (A1, @prop:add-vector), dolayısıyla $\dim U = d$. $T$ operatörü $T^i v$'yi $T^{i+1} v$'ye gönderir. $i < d - 1$ için bu, $U$'yu geren vektörlerden biridir; $i = d - 1$ için ise $d$'nin seçimi gereğince $U$ içindedir. Yani $U$ değişmezdir. $W$ değişmez ve $v$'yi içeriyorsa, tümevarımla her $T^i v$'yi içerir, dolayısıyla $U$'yu da içerir.
:::

Bölüm 7, $U$ alt uzayına $v$'nin devirli alt uzayı der ve rasyonel kanonik biçimi bu tür alt uzaylardan kurar. Bir özvektör için $d = 1$'dir ve $U$ onun doğrusudur.

::: definition def:inv-restriction (Kısıtlama)
$U$, $T$ altında değişmez olsun. $T|_U(u) = Tu$ ile verilen $T|_U \colon U \to U$ operatörüne $T$'nin $U$'ya **kısıtlama**sı (restriction) denir.
:::

::: lean def:inv-restriction
:::

Kısıtlama, $T$ doğrusal olduğu için doğrusaldır ve $U$ değişmez olduğu için $U$ üzerinde bir operatördür. Özvektörleri, $T$'nin $U$ içinde bulunan özvektörleridir. Açılış örneğinde $A$'nın $z = 0$ düzlemine kısıtlaması, $e_1, e_2$ tabanında $\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$ matrisine sahiptir.

::: example ex:inv-rotations (Dönmeler)
1. $R$, $\mathbb{R}^2$'nin, $\pi$'nin katı olmayan bir $\theta$ açısı kadar dönmesi olsun. $R$ sıfırdan farklı her vektörü kendi doğrusunun dışına çevirir, bu yüzden özvektörü ve değişmez doğrusu yoktur. Tek değişmez alt uzayları $\{0\}$ ve $\mathbb{R}^2$'dir.
2. $R$, $\mathbb{R}^3$'ün, $a$ birim vektöründen geçen $L$ doğrusu etrafında böyle bir $\theta$ açısı kadar dönmesi olsun. O zaman $L$ değişmezdir ve $R|_L$ birim dönüşümdür. $L^\perp$ düzlemi de değişmezdir, çünkü $R$, $a$'ya dik açıları korur ve $R|_{L^\perp}$ düzlemin $\theta$ kadar dönmesidir. @fig:inv-rotation-invariant içindeki resim her ikisini gösteriyor. $\{0\}$ ve $\mathbb{R}^3$ dışındaki değişmez alt uzaylar yalnızca bu ikisidir (@exr:inv-rotation).
:::

::: figure fig:inv-rotation-invariant {fig=a2-inv-rotation-invariant width=0.6}
$\mathbb{R}^3$'ün $L$ ekseni etrafında bir dönmesi. $L$'nin her vektörü sabit kalır ve $L^\perp$ düzlemi kendi içinde döner: $x$, aynı düzlem içindeki $Rx$'e gider.
:::

::: example ex:inv-derivative (Türev)
$D$, derecesi en çok $n$ olan polinomların $\mathcal{P}_n$ uzayı üzerinde türev olsun. Derecesi en çok $k$ olan bir polinomun türevinin derecesi en çok $k - 1$'dir. Bu yüzden $k \leq n$ olan her $\mathcal{P}_k$, $D$ altında değişmezdir ve bu uzaylar $\mathcal{P}_0 \subset \mathcal{P}_1 \subset \dots \subset \mathcal{P}_n$ zincirini oluşturur. @exr:inv-derivative alıştırmasına göre değişmez alt uzaylar yalnızca bunlar ve $\{0\}$'dır. $v = x^n$ için @prop:inv-smallest-invariant içindeki alt uzay, $d = n + 1$ ile $\mathcal{P}_n$'nin tamamıdır.
:::

::: example ex:inv-shift (Kaydırma)
$S$, $F^n$ üzerinde $S(x_1, x_2, \dots, x_n) = (0, x_1, \dots, x_{n-1})$ kaydırması olsun. İlk $j$ elemanı $0$ olan vektörler, $j = 0, \dots, n$ için bir değişmez alt uzay oluşturur: kaydırma sıfırları sağa taşır ve bir sıfır daha ekler. Tek özdeğer $0$'dır ve tek özvektörler $e_n$'in katlarıdır.
:::

::: proposition prop:inv-sum-intersection (Toplamlar ve kesişimler)
$U$ ve $W$, $T$ altında değişmezse $U + W$ ve $U \cap W$ de $T$ altında değişmezdir. $T$ altında değişmez olan her alt uzay, her $\lambda$ skaleri için $T - \lambda I$ altında ve $T^2$ altında da değişmezdir.
:::

::: proof
$T(u + w) = Tu + Tw$, $U + W$ içindedir. $v$ hem $U$ hem $W$ içindeyse $Tv$ de ikisinin içindedir. $u \in U$ için $(T - \lambda I)u = Tu - \lambda u$, $U$ içindedir ve $T^2 u = T(Tu)$ de $U$ içindedir.
:::

::: lean prop:inv-sum-intersection
:::

::: pitfall pit:inv-not-fixed (Değişmez, sabit demek değildir)
Değişmez bir alt uzay bir bütün olarak kendi içine gider ama vektörleri yer değiştirebilir. @ex:inv-rotations içindeki dönme $L^\perp$ düzlemini korur ve onun sıfırdan farklı hiçbir vektörünü sabit bırakmaz. Ayrıca $T$'nin $U$'yu $U$'nun üzerine göndermesi gerekmez: sıfır operatörü her alt uzayı korur ve onu $\{0\}$'a gönderir.
:::

::: check chk:inv-invariant
$(1, 1)$'den geçen doğru, $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ altında değişmez mi? $\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$ altında?
:::
