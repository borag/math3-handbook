---
title: "Örtülerle takip"
source: content/A10-homological-algebra/01-chain-complexes/03-chcx-covers.md
source_hash: "dfd13b41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Elemansız bir nesnenin elemanları

Bir diyagram takibi elemanların izini sürer. Bir Abel kategorisinin bir nesnesinin elemanları yoktur, ama ona her $X$ nesnesinden gelen $x\colon X \to A$ morfizmaları vardır. Bunları eleman olarak kullanırız. Bir $f\colon A \to B$ morfizması $x$'i $fx$'e gönderir ve $f$, ancak ve ancak $fx = 0$ eşitliğinden $x = 0$ çıkıyorsa monodur. Takibin tek bir adımı geçersizdir: $f\colon A \to B$ epi ise bir $x\colon X \to B$ morfizması, $y\colon X \to A$ olmak üzere $fy$ biçiminde olmayabilir. $\mathbb{Z}/4 \to \mathbb{Z}/2$ ve $x = 1_{\mathbb{Z}/2}$ için böyle bir $y$ yoktur, çünkü her $\mathbb{Z}/2 \to \mathbb{Z}/4$ homomorfizmasının değerleri $\{0, 2\}$ içindedir. Ama $X$'in yerine, onun üzerine örten bir morfizması olan bir nesne koyabiliriz.

::: proposition prop:chcx-covers (Epimorfizmalar ve örtüler)
Bir Abel kategorisinde bir $f\colon A \to B$ morfizması, ancak ve ancak her $x\colon X \to B$ için $fy = xp$ olan bir $p\colon Y \to X$ episi ve bir $y\colon Y \to A$ morfizması varsa epidir.
:::

::: proof
$f$ epi ve $x\colon X \to B$ olsun. $r = (x, -f)\colon X \oplus A \to B$ alın ve $(p, y)\colon Y \to X \oplus A$, $r$'nin bir çekirdeği olsun. O zaman $xp = fy$'dir ve $p$'nin epi olduğunu göstereceğiz. $h\colon X \to T$, $hp = 0$ eşitliğini sağlasın. O zaman $(h, 0)\colon X \oplus A \to T$, $r$'nin çekirdeği üzerinde $0$'dır. $f$ epi olduğundan $r$ epidir, dolayısıyla $r$, çekirdeğinin koçekirdeğidir ve bir $v\colon B \to T$ için $(h, 0) = vr$ olur. Demek ki $vf = 0$'dır ve $f$ epi olduğundan $v = 0$'dır. Demek ki $h = vx = 0$ olur.

Tersine, $x = 1_B$ alın. O zaman $fy = p$ epidir, dolayısıyla $f$ epidir.
:::

::: lean prop:chcx-covers
:::

$p\colon Y \to X$'e $X$'in bir *örtüsü* deriz ve $x$'in *bir örtüden sonra* $A$'ya kaldırıldığını söyleriz. @fig:chcx-cover ispattaki kareyi ve örneği gösterir.

::: figure fig:chcx-cover {fig=a10-chcx-cover width=0.95}
Bir örtüden sonra bir kaldırma. Solda: $f$ epidir ve $x$, $p$ örtüsünden sonra $A$'ya kaldırılır. Sağda: $\mathbb{Z}/2$'nin birim dönüşümü $\mathbb{Z}/4 \to \mathbb{Z}/2$ boyunca kaldırılamaz, ama $\mathbb{Z}/4 \to \mathbb{Z}/2$ örtüsünden sonra kaldırılır; kaldırma, $\mathbb{Z}/4$'ün birim dönüşümüdür.
:::

::: proposition prop:chcx-exact-covers (Tamlık ve örtüler)
$A \xrightarrow{f} B \xrightarrow{g} C$, $gf = 0$ eşitliğini sağlasın. Bu dizi, ancak ve ancak $gx = 0$ olan her $x\colon X \to B$ için $fy = xp$ olan bir $p\colon Y \to X$ örtüsü ve bir $y\colon Y \to A$ varsa $B$'de tamdır.
:::

::: proof
$j\colon K \to B$, $g$'nin bir çekirdeği olsun ve $e\colon A \to K$ ile $f = je$ yazın. Dizi, ancak ve ancak $e$ epi ise tamdır. $gx = 0$ olan $x$ morfizmaları, $x'\colon X \to K$ olmak üzere $jx'$ morfizmalarıdır ve $j$ mono olduğundan $fy = xp$ ile $ey = x'p$ aynı şeyi söyler. Demek ki önerme, $e$ için @prop:chcx-covers önermesidir.
:::

::: lean prop:chcx-exact-covers
:::

Bir takibin morfizma tanımlaması da gerekir.

::: lemma lem:chcx-descent (Bir örtü boyunca inme) {lean="none: the proof is long and is left to a later pass"}
$p\colon Y \to X$ bir örtü ve $y\colon Y \to T$ bir morfizma olsun. $y = xp$ olan bir $x\colon X \to T$, ancak ve ancak $pu = 0$ olan her $u\colon U \to Y$ için $yu = 0$ ise vardır. Bu $x$ biriciktir.
:::

::: proof
$y = xp$ ise $yu = xpu = 0$ olur. Tersine, $u$, $p$'nin bir çekirdeği olsun. $p$ epi olduğundan $u$'nun bir koçekirdeğidir ve $yu = 0$ biricik bir $x$ verir.
:::

Demek ki elemanlarla yapılan bir takip, şu kurallarla $\mathcal{A}$'da bir ispata dönüşür.

1. $A$'nın bir elemanı bir $x\colon X \to A$ morfizmasına dönüşür. Toplamlar ve farklar $\operatorname{Hom}(X, A)$'dakilerdir.
2. “Bir ters görüntü seçin” sözü “bir örtüden sonra bir $y$ vardır” sözüne dönüşür. Sonra o ana kadar seçilen bütün morfizmaların örtüyle bileşkesini alırız ve adlarını değiştirmeyiz.
3. Bir örtüden sonra geçerli olan bir eşitlik ondan önce de geçerlidir, çünkü bir örtü epidir.
4. “Bu, seçime bağlı değildir” sözü @lem:chcx-descent lemmasına dönüşür.

$f$ ve $x$ yerine onları alan @prop:chcx-covers gereğince, $Y \to X$ ve $Y' \to X$ örtülerinin ortak bir örtüsü vardır. Demek ki bir takip, gerektiği kadar örtü kullanabilir. Demetler için bir örtü, bir açık örtünün yaptığını yapar: bir bölüm demetinin bir kesiti yalnızca daha küçük açık kümeler üzerinde kaldırılır.

## Beş lemması

::: theorem thm:chcx-five (Beş lemması)
Bir Abel kategorisindeki şu diyagram
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow a_1 & & \downarrow a_2 & & \downarrow a_3 & & \downarrow a_4 & & \downarrow a_5 \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
değişmeli ve satırları tam olsun.

1. $a_2$ ve $a_4$ mono ve $a_1$ epi ise $a_3$ monodur.
2. $a_2$ ve $a_4$ epi ve $a_5$ mono ise $a_3$ epidir.
3. $a_1$ epi, $a_2$ ve $a_4$ izomorfizma ve $a_5$ mono ise $a_3$ bir izomorfizmadır.
:::

::: proof
Madde 1 için $x\colon X \to A_3$, $a_3 x = 0$ eşitliğini sağlasın. O zaman $a_4 f_3 x = g_3 a_3 x = 0$'dır, dolayısıyla $f_3 x = 0$ olur. Bir örtüden sonra $x = f_2 y$'dir. O zaman $g_2 a_2 y = a_3 f_2 y = 0$'dır, dolayısıyla bir örtüden sonra $a_2 y = g_1 z'$ ve bir örtü daha alınınca $z' = a_1 z$ olur. Şimdi $a_2 f_1 z = g_1 a_1 z = a_2 y$'dir, dolayısıyla $f_1 z = y$ ve $x = f_2 f_1 z = 0$ olur. Bu eşitlik örtülerden önce de geçerlidir.

Madde 2, $\mathcal{A}^{\mathrm{op}}$'ta madde 1'dir. Madde 3 için: bir Abel kategorisinde hem mono hem epi olan bir morfizma bir izomorfizmadır.
:::

::: lean thm:chcx-five
:::

F6 bu lemmaları modüller için ispatlar ve onları, ispatlamadığı gömme teoremiyle (@thm:abc-freyd-mitchell) aktarır. Yukarıdaki ispatın bir gömmeye ihtiyacı yoktur.

## Yılan lemması

::: theorem thm:chcx-snake (Yılan lemması)
Bir Abel kategorisindeki şu diyagram
$$ \begin{array}{ccccccccc} & & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & & \end{array} $$ {#eq:chcx-snake-diagram}
değişmeli ve satırları tam olsun. $\kappa\colon \ker c \to C$ ve $\pi\colon A' \to \operatorname{coker} a$ kanonik morfizmalar olsun. Şu özelliği olan biricik bir $\delta\colon \ker c \to \operatorname{coker} a$ vardır:
$$ \text{eğer } p \text{ örtüsünün hedefi } X \text{ ve } gy = \kappa x p, \ f'w = by, \ \text{ ise } \ \delta x p = \pi w $$ {#eq:chcx-snake-rule}
bütün $x\colon X \to \ker c$, $p\colon Y \to X$, $y\colon Y \to B$ ve $w\colon Y \to A'$ için geçerlidir. Şu dizi
$$ \ker a \to \ker b \to \ker c \xrightarrow{\ \delta\ } \operatorname{coker} a \to \operatorname{coker} b \to \operatorname{coker} c $$ {#eq:chcx-snake}
tamdır. $f$ mono ise $\ker a \to \ker b$ de monodur. $g'$ epi ise $\operatorname{coker} b \to \operatorname{coker} c$ de epidir. $\delta$ morfizması doğaldır: diyagramdan ikinci bir diyagrama giden bir morfizma, iki bağlantı morfizmasıyla değişmeli bir kare verir.
:::

::: proof
*Kuruluş.* $g$ episi için @prop:chcx-covers gereğince $gy = \kappa p$ olan bir $p\colon Y \to \ker c$ örtüsü ve bir $y\colon Y \to B$ vardır. O zaman $g'by = cgy = c\kappa p = 0$'dır, dolayısıyla biricik bir $w\colon Y \to A'$ için $by = f'w$ olur. $\pi w$'yi $p$ boyunca indirmek için $u\colon U \to Y$, $pu = 0$ eşitliğini sağlasın. O zaman $gyu = 0$'dır, dolayısıyla bir örtüden sonra $yu = fv$ olur. Demek ki $f'wu = bfv = f'av$'dir ve $f'$ mono olduğundan $wu = av$ olur. Demek ki $\pi wu = 0$'dır ve @lem:chcx-descent, $\delta p = \pi w$ olan biricik bir $\delta$ verir.

*Kural.* $x, p_1, y_1, w_1$, @eq:chcx-snake-rule kuralındaki gibi olsun. $p$ epi olduğundan, bir örtüden sonra bir $t$ için $x p_1 = p t$ olur. O zaman $g(y_1 - yt) = \kappa(xp_1 - pt) = 0$'dır, dolayısıyla bir örtüden sonra $y_1 - yt = fv$ olur. Önceki gibi $w_1 - wt = av$'dir, dolayısıyla $\pi w_1 = \pi wt = \delta pt = \delta x p_1$ olur. $x = 1$ ile kural $\delta$'yı belirler.

*Tamlık.* Komşu iki morfizmanın bileşkeleri $0$'dır. $\delta$'yı içeren iki bileşke için bu, kuraldan çıkar. $x$, $\ker b$'den geliyorsa $w = 0$ alın. $\pi w$ ise $f'w = by$'nin $\operatorname{coker} b$'deki sınıfına gider ve bu $0$'dır. Şimdi @prop:chcx-exact-covers önermesini kullanıyoruz.

- $\ker b$'de: $x\colon X \to B$, $bx = 0$ ve $gx = 0$ eşitliklerini sağlasın. Bir örtüden sonra $x = fv$'dir. O zaman $f'av = bfv = 0$'dır, dolayısıyla $av = 0$ olur ve $v$, $\ker a$ üzerinden çarpanlara ayrılır.
- $\ker c$'de: $\delta x = 0$ olsun ve bir örtüden sonra $y$ ve $w$'yi kuraldaki gibi seçin. O zaman $\pi w = 0$'dır, dolayısıyla bir örtüden sonra $w = av$ olur. Demek ki $b(y - fv) = f'w - f'av = 0$'dır ve $y - fv$, $\ker b$ üzerinden çarpanlara ayrılır ve $gy = \kappa x$'e gider.
- $\operatorname{coker} a$'da: $x\colon X \to \operatorname{coker} a$, $\operatorname{coker} b$'de $0$'a gitsin. Bir örtüden sonra $x = \pi w$, bir örtü daha alınınca $f'w = by$ olur. O zaman $cgy = g'f'w = 0$'dır, dolayısıyla bir $z$ için $gy = \kappa z$ olur ve kural $\delta z = \pi w = x$ verir.
- $\operatorname{coker} b$'de: $\mathcal{A}^{\mathrm{op}}$'taki diyagram aynı biçimdedir ve orada bu, $\ker b$ durumudur.

$f$ mono ise $\ker a$'ya kısıtlaması da monodur ve $g'$ hakkındaki iddia bunun dualidir.

*Doğallık.* $\varphi\colon \ker c \to \ker \tilde c$ ve $\psi\colon \operatorname{coker} a \to \operatorname{coker} \tilde a$, bağlantı morfizması $\tilde\delta$ olan ikinci bir diyagrama giden bir morfizmadan gelsin. Kuruluştaki $y$ ve $w$'nin bu morfizmayla bileşkesini alın. $x = \varphi$ ile $\tilde\delta$ için olan kural $\tilde\delta \varphi p = \psi \pi w = \psi \delta p$ verir, dolayısıyla $\tilde\delta\varphi = \psi\delta$ olur.
:::

::: lean thm:chcx-snake
:::

@eq:chcx-snake-rule kuralı A6'nın (@thm:exsq-snake) tarifidir: kaldırın, $b$'yi uygulayın, geri çekin, sınıfı alın. İçinde işaret yoktur.

::: lemma lem:chcx-three-by-three (Üçe üç lemması) {lean="none: the proof is long and is left to a later pass"}
Bir Abel kategorisindeki şu diyagram
$$ \begin{array}{ccccccccc} 0 & \to & A_1 & \xrightarrow{u_1} & A_2 & \xrightarrow{u_2} & A_3 & \to & 0 \\ & & \downarrow \alpha_1 & & \downarrow \alpha_2 & & \downarrow \alpha_3 & & \\ 0 & \to & B_1 & \xrightarrow{v_1} & B_2 & \xrightarrow{v_2} & B_3 & \to & 0 \\ & & \downarrow \gamma_1 & & \downarrow \gamma_2 & & \downarrow \gamma_3 & & \\ 0 & \to & C_1 & \xrightarrow{w_1} & C_2 & \xrightarrow{w_2} & C_3 & \to & 0 \end{array} $$
değişmeli olsun ve $0 \to A_j \to B_j \to C_j \to 0$ sütunları tam olsun.

1. İlk iki satır tam ise üçüncü satır da tamdır.
2. Son iki satır tam ise birinci satır da tamdır.
3. Birinci ve üçüncü satır tam ve $v_2 v_1 = 0$ ise ikinci satır tamdır.
:::

::: proof
Madde 1 için @thm:chcx-snake teoremini ilk iki satıra uygulayın. $\alpha_j$'lerin çekirdekleri $0$, koçekirdekleri $C_j$'lerdir, dolayısıyla @eq:chcx-snake üçüncü satırdır. Madde 2 bunun dualidir.

Madde 3 için $v_1 x = 0$ olsun. O zaman $w_1\gamma_1 x = \gamma_2 v_1 x = 0$'dır, dolayısıyla $\gamma_1 x = 0$ ve $x = \alpha_1 s$ olur. Şimdi $\alpha_2 u_1 s = v_1\alpha_1 s = 0$, $s = 0$ verir, dolayısıyla $v_1$ monodur. Dual olarak $v_2$ epidir. $B_2$'de $v_2 x = 0$ olsun. O zaman $w_2 \gamma_2 x = 0$'dır, dolayısıyla bir örtüden sonra $B_1$'e giden bir $y$ için $\gamma_2 x = w_1 \gamma_1 y$ olur. Demek ki $\gamma_2(x - v_1 y) = 0$ ve $x - v_1 y = \alpha_2 s$'dir. O zaman $\alpha_3 u_2 s = v_2 x - v_2 v_1 y = 0$'dır, dolayısıyla $u_2 s = 0$ ve bir örtüden sonra $s = u_1 t$ olur. Demek ki $x = v_1(y + \alpha_1 t)$'dir.
:::

::: check chk:chcx-covers
1. $\mathsf{Mod}_R$'de @prop:chcx-covers önermesindeki $Y$ örtüsü neden her zaman serbest bir modül olarak alınabilir?
2. $\delta$'nın kuruluşunda hangi adım $f'$'nün mono olduğunu, hangisi $B$'deki tamlığı kullanır?
3. $v_2v_1 \neq 0$ olan ve @lem:chcx-three-by-three lemmasının 3. maddesinin öteki bütün varsayımlarını sağlayan bir diyagram verin. (İpucu: $A_1 = 0$, $A_2 = A_3$ ve $C_3 = 0$ alın.)
:::
