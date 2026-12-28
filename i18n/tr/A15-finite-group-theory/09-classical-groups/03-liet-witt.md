---
title: Witt genişletme teoremi
source: content/A15-finite-group-theory/09-classical-groups/03-liet-witt.md
source_hash: "70b8d2dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{GL}_n(q)$ grubu her tabanı başka her tabana gönderir. Bir formu koruyan bir grup bunu yapamaz, çünkü $B(v, w)$ sayılarını korur. Sıradaki teorem başka bir engel olmadığını söyler. Teorem, karakteristiği 2'den farklı cisimler üzerindeki kuadratik formlarla çalışan Witt'e dayanır [@witt1937]. Bu **Witt genişletme teoremi**ni (Witt's extension theorem) her üç form türü için de ispatlıyoruz.

::: theorem thm:liet-witt (Witt genişletme teoremi) {lean="none: Mathlib does not have this theorem for these forms"}
$V$, @def:liet-forms tanımındaki gibi dejenere olmayan bir formu olan bir uzay olsun. $U$ bir alt uzay ve $g \colon U \to V$ bir izometri olsun. 3. durumda, $q$ çift sayı ve $\dim V$ tek sayı ise ayrıca $g(U \cap V^\perp) = g(U) \cap V^\perp$ olduğunu varsayın. O zaman $g$, bir $V \to V$ izometrisine genişler.
:::

Ek koşul gereklidir. $V$'nin bir izometrisi $V^\perp$'yi kendisine gönderir. $Q = xy + z^2$ olan $\mathbb{F}_2^3$ uzayında $r = (0, 0, 1)$ ve $u = (1, 1, 0)$ olsun. O zaman $Q(r) = Q(u) = 1$'dir ve $r \mapsto u$ iki doğru arasında bir izometridir. Bunun hiçbir genişlemesi yoktur, çünkü $r \in V^\perp$ ve $u \notin V^\perp$'dir.

::: proof
*İspatın planı.* $g$'yi her seferinde bir boyut genişletiriz. Bir düzeltmeden sonra $g$, $U$'nun bir $U_0$ hiperdüzlemi üzerinde birim dönüşümdür ve fazladan bir $u$ vektörünü $u + p$'ye götürür. $B(p, u) \ne 0$ ise $V$'nin basit bir izometrisi aynı şeyi yapar. Değilse $p$ izotroptur ve $g$'yi önce $\{p\}^\perp$ hiperdüzlemine, sonra $V$'ye genişletiriz, bkz. @fig:liet-witt. $V^\perp \ne 0$ durumu sonda gelir.

Önce $V^\perp = 0$ olsun. $\dim U$ üzerinden tümevarım kullanırız. $U = 0$ için birim dönüşüm bir genişlemedir.

*Adım 1: indirgeme.* $U_0$, $U$'nun $\dim U_0 = \dim U - 1$ olan bir alt uzayı olsun. Tümevarımla $V$'nin, $U_0$ üzerinde $g$ ile aynı olan bir $h$ izometrisi vardır. $h^{-1}g$'nin bir $k$ genişlemesi varsa $hk$, $g$'yi genişletir. Demek ki $g$'nin yerine $h^{-1}g$ koyabilir ve $v \in U_0$ için $g(v) = v$ olduğunu varsayabiliriz. $u \in U$ ve $u \notin U_0$ olsun; $p = g(u) - u$ alalım. $p = 0$ ise birim dönüşüm bir genişlemedir. $p \ne 0$ olsun. $v \in U_0$ için $B(v, p) = B(gv, gu) - B(v, u) = 0$'dır. Demek ki $U_0 \subset \{p\}^\perp$'dir. $g$, $u$'da formu koruduğundan şu geçerlidir:
$$
B(u, p) + B(p, u) + B(p, p) = 0, \qquad \text{ve 3. durumda } \ B(p, u) + Q(p) = 0 .
$$ {#eq:liet-witt-p}

*Adım 2: $\beta = B(p, u) \ne 0$ durumu.* $\lambda_v = \beta^{-1}B(p, v)$ olmak üzere $T(v) = v + \lambda_vp$ olsun. O zaman $U_0$ üzerinde $T(v) = v$ ve $T(u) = u + p = g(u)$ olur. $T$'nin formu koruduğunu kontrol edelim. 3. durumda $Q(Tv) = Q(v) + \lambda_v\cdot\beta\lambda_v + \lambda_v^2Q(p)$'dir ve bu, @eq:liet-witt-p gereğince $Q(v)$'dir. 1. ve 2. durumda $B(Tv, Tw) - B(v, w) = \lambda_wB(v, p) + \bar\lambda_vB(p, w) + \bar\lambda_v\lambda_wB(p, p)$'dir; burada üst çizgi 1. durumda birim dönüşümdür. 1. durumda $B(v, p) = -\beta\lambda_v$, $B(p, w) = \beta\lambda_w$ ve $B(p, p) = 0$'dır, bu yüzden toplam 0'dır. 2. durumda $B(v, p) = \bar\beta\bar\lambda_v$ ve $B(p, w) = \beta\lambda_w$'dir, @eq:liet-witt-p gereğince de $B(p, p) = -\beta - \bar\beta$'dır. Toplam $\bar\lambda_v\lambda_w(\bar\beta + \beta - \beta - \bar\beta) = 0$'dır. $B$'yi koruyan bir $V \to V$ doğrusal dönüşümü birebirdir, çünkü $V^\perp = 0$'dır. Demek ki $T$ bir izometridir ve $g$'yi genişletir.

*Adım 3: $B(p, u) = 0$ durumu, bir hiperdüzleme genişletme.* @eq:liet-witt-p gereğince $p$ vektörü izotroptur. 1. durumda bunun için gösterilecek bir şey yoktur. $H = \{p\}^\perp$ olsun. Boyutu $\dim V - 1$'dir ve $p$'yi, $U_0$'ı, $u$'yu ve $g(u) = u + p$'yi içerir. Demek ki $U$ ve $g(U)$, $H$'nin alt uzaylarıdır. $H = U \oplus W = g(U) \oplus W$ olan bir $W$ alt uzayı istiyoruz. $g(U) = U$ ise $U$'nun $H$ içindeki herhangi bir tümleyeni işe yarar. $g(U) \ne U$ ise $p \notin U$ ve $p \notin g(U)$'dur; ayrıca $U \oplus \langle p \rangle = U + g(U) = g(U) \oplus \langle p \rangle$'dir. $C$, $U + g(U)$'nun $H$ içindeki bir tümleyeni olsun. O zaman $W = \langle p \rangle \oplus C$ istenen özelliği taşır. Şimdi $g$'yi, $w \in W$ için $g(w) = w$ alarak $H$'ye genişletin. Bu $H \to H$ dönüşümü birebir örtendir. Bir izometridir, çünkü $w \in W$ ve $v_0 \in U_0$ olmak üzere $v = v_0 + au$ için $B(gv, gw) - B(v, w) = B(ap, w) = 0$'dır.

*Adım 4: $V$'ye genişletme.* $\{p\}^\perp = H$ olduğundan $H$'nin $H$'ye ortogonal olan vektörleri $p$'nin katlarıdır. $g \colon H \to H$ izometrisi bu doğruyu korur, bu yüzden $\mu \ne 0$ olmak üzere $g(p) = \mu p$'dir. @lem:liet-hyperbolic gereğince $B(p, z) = 1$ olan izotrop bir $z$ vardır. O zaman $z \notin H$ ve $V = H \oplus \langle z \rangle$'dir. Şu koşulu sağlayan izotrop bir $z'$ arıyoruz:
$$
B(gh, z') = B(h, z) \quad \text{şunların hepsi için: } h \in H .
$$ {#eq:liet-witt-z}
$V^\perp = 0$ ve $g$, $H$'nin birebir örten bir dönüşümü olduğundan, @eq:liet-witt-z koşulunu sağlayan bir $z''$ vektörü vardır. $gh \in H$ olduğundan her $z'' + ap$ de onu sağlar. $h = p$ alarak $B(p, z'') \ne 0$ olduğunu görürüz. 1. durumda $z' = z''$ olsun. 3. durumda $Q(z'' + ap) = Q(z'') + aB(p, z'')$, $a$'nın bir değeri için 0'dır. 2. durumda $B$'nin $z'' + ap$'deki değeri $c = \bar aB(p, z'')$ olmak üzere $B(z'', z'') + c + \bar c$'dir ve bu, uygun bir $c$ için 0'dır, çünkü $c + \bar c$, $\mathbb{F}_q$'daki bütün değerleri alır. Demek ki $z'$ vardır. $g$'yi $g(z) = z'$ alarak $V$'ye genişletin. Bu doğrusal dönüşüm formu $H$ üzerinde ve $z$'de korur; $h \in H$ için $B(h, z)$'yi de korur. Demek ki formu $V$ üzerinde korur ve bir izometridir.

*Adım 5: $V^\perp \ne 0$ durumu.* @lem:liet-hyperbolic gereğince bu, $q$'nun çift, $\dim V$'nin tek sayı olduğu 3. durumdur ve $Q(r) \ne 0$ olmak üzere $V^\perp = \langle r \rangle$'dir. $r \notin U$ ise varsayım gereğince $r \notin g(U)$'dur. $g$'yi $g(r) = r$ alarak $U \oplus \langle r \rangle$'ye genişletiriz. Form korunur, çünkü bütün $v$'ler için $Q(v + ar) = Q(v) + a^2Q(r)$'dir. Öyleyse $r \in U$ olsun. O zaman $g(r) = ar$'dir ve $Q(g(r)) = Q(r)$, $a^2 = 1$ ve $a = 1$ verir.

$V/\langle r \rangle$ üzerinde $B$ formu, dejenere olmayan bir alterne form verir ve $g$, bir $U/\langle r \rangle \to V/\langle r \rangle$ izometrisi verir. Birinci kısım gereğince bu, $V/\langle r \rangle$'nin 1. durumdaki anlamda bir $\tilde g$ izometrisine genişler. $v \in V$ olsun. $\tilde g(v + \langle r \rangle)$ yan kümesinde $Q(v') = Q(v)$ olan tam olarak bir $v'$ vektörü vardır, çünkü $Q(w + ar) = Q(w) + a^2Q(r)$'dir ve kare alma $\mathbb{F}_q$'nun birebir örten bir dönüşümüdür. $g(v) = v'$ alın. Bu, $U$ üzerinde eski $g$ ile aynıdır. $v, w \in V$ için $B(v', w') = B(v, w)$'dir, bu yüzden $Q(v' + w') = Q(v + w)$ olur. Demek ki $v' + w'$, $(v + w)'$ vektörüdür. Aynı biçimde $av' = (av)'$ olur. Dolayısıyla $g$ doğrusaldır ve $Q$'yu korur. $v' = 0$ ise $v \in \langle r \rangle$ ve $Q(v) = 0$'dır, bu yüzden $v = 0$ olur. Demek ki $g$ bir izometridir.
:::

::: figure fig:liet-witt {fig=a15-liet-witt width=0.8}
İspatın ikinci durumu. Gri düzlem $H = \{p\}^\perp$'dir. İzometri $u$'yu $g(u) = u + p$'ye götürür ve önce $H$'ye genişletilir. Sonra $H$'nin dışındaki bir $z$ vektörü, $g(H)$ ile değerleri $z$'nin $H$ ile değerleriyle aynı olan bir $z'$ vektörüne götürülür.
:::

::: example ex:liet-witt-steps (Adım adım bir genişletme)
$Q = x^2 + y^2 + z^2$ ile $V = \mathbb{F}_3^3$ olsun. Burada $B(v, w) = 2(v_1w_1 + v_2w_2 + v_3w_3)$'tür. $u = (1, 1, 1)$ vektörü izotroptur.

*Birinci izometri:* $g(u) = (1, -1, 1)$. O zaman $p = (0, 1, 0)$ ve $\beta = B(p, u) = 2 \ne 0$'dır. Adım 2 gereğince $T(v) = v + v_2p$, $g$'yi genişletir. Bu, $(v_1, v_2, v_3) \mapsto (v_1, -v_2, v_3)$ dönüşümüdür.

*İkinci izometri:* $g(u) = -u$. Şimdi $p = -2u = u$ ve $B(p, u) = 0$'dır. $H = \{u\}^\perp$'de $w = (1, -1, 0)$ olmak üzere $W = \langle w \rangle$ alabiliriz, dolayısıyla $g(w) = w$ olur. $z = (-1, -1, 1)$ vektörü izotroptur ve $B(u, z) = 1$ ile $B(w, z) = 0$'ı sağlar. Adım 4 için $B(-u, z') = 1$ ve $B(w, z') = 0$ gerekir ve $z' = -z$ ikisini de sağlar. Genişleme $\langle u, z \rangle$ üzerinde $-1$, $\langle w \rangle$ üzerinde 1'dir.
:::

Tümüyle izotrop iki alt uzay arasındaki birebir örten bir doğrusal dönüşüm her zaman bir izometridir.

::: corollary cor:liet-witt (İzometri grubu neleri götürebilir) {lean="none: follows from the theorem, which Mathlib does not have"}
$V$, dejenere olmayan bir formu olan bir uzay ve $G$, $V$'nin bütün izometrilerinin grubu olsun.

1. $G$, her $k$ için, boyutu $k$ olan tümüyle izotrop alt uzaylar üzerinde geçişlidir. Böyle bir $T$ alt uzayının sabitleyeni $T$ üzerinde bütün $\mathrm{GL}(T)$ grubunu indükler.
2. $G$, izotrop vektörler üzerinde ve hiperbolik ikililer üzerinde geçişlidir.
3. Tümüyle izotrop her alt uzay, boyutu Witt indeksine eşit olan, tümüyle izotrop bir alt uzayın içindedir.
4. $U_1, U_2$, $V$'nin, üzerlerinde $B$'nin radikali 0 olan izometrik alt uzayları olsun. O zaman $U_1^\perp$ ile $U_2^\perp$ izometriktir.
:::

::: proof
$T$ tümüyle izotropsa $T \cap V^\perp = 0$'dır, çünkü $V^\perp$ anizotroptur. $B$'nin $U$ üzerindeki radikali 0 ise yine $U \cap V^\perp = 0$'dır. Demek ki teoremdeki ek koşul aşağıdaki bütün durumlarda sağlanır.

1\. madde, birebir örten bir $T \to T'$ doğrusal dönüşümü ve $\mathrm{GL}(T)$'nin elemanları için teoremin kendisidir. 2. maddede dönüşümler $v \mapsto v'$ ve $e \mapsto e', f \mapsto f'$'dür. 3. madde için $T'$, boyutu en büyük olan tümüyle izotrop bir alt uzay olsun ve $T_1 \le T'$, $\dim T_1 = \dim T$ olsun. $g(T_1) = T$ ise $T \le g(T')$ olur. 4. madde için bir $U_1 \to U_2$ izometrisini bir $g \in G$'ye genişletin. O zaman $g(U_1^\perp) = U_2^\perp$ olur.
:::

4\. madde, izometrik toplananların sadeleştirilebileceğini söyler. T5'te bu teorem genel bir cisim üzerindeki kuadratik formlar için vardır.

Gruplar izotrop noktalar üzerinde etki eder. $V$'nin bir *noktası*, Bölüm 8'deki gibi, 1 boyutlu bir alt uzaydır ve vektörleri izotropsa izotroptur.

::: definition def:liet-polar-space (Polar uzay) {lean="none: not in Mathlib"}
$V$, dejenere olmayan bir formu olan bir uzay olsun. İzotrop noktaların kümesine, tümüyle izotrop alt uzaylarla birlikte, $V$'nin **polar uzay**ı (polar space) denir. $B(x, y) = 0$ ise iki izotrop $x, y$ noktası *doğrudaştır*.
:::

Demek ki doğrudaş farklı iki nokta tümüyle izotrop bir düzlem gerer ve buna polar uzayın bir *doğrusu* deriz. Bu doğruda $q + 1$ nokta, Hermitsel durumda $q^2 + 1$ nokta vardır. Kısım 9.1'in resmi bir örnektir ve orada bulduğumuz kural genel olarak geçerlidir. $x$ izotrop bir nokta ve $L$ bir doğru olsun. $L$ üzerinde $B(x, y) = 0$ olan $y$ noktaları, $L$ üzerindeki bir doğrusal formun çekirdeğini oluşturur. Demek ki $x$, $L$'nin ya tam olarak bir noktasıyla ya da bütün noktalarıyla doğrudaştır.

::: check chk:liet-witt
1. $Q = xy$ ile $V = \mathbb{F}_5^2$ olsun. Hangi $V \to V$ izometrileri $(1, 0) \mapsto (2, 0)$ dönüşümünü genişletir?
2. $V = \mathbb{F}_2^4$, Kısım 9.1'deki formla alınsın. $V$'nin kaç izometrisi $\{0, 1000, 0010, 1010\}$ düzleminin birim dönüşümünü genişletir?
3. İspat, $B(p, z'')$'nün 0 olmadığını nerede kullanır?
:::
