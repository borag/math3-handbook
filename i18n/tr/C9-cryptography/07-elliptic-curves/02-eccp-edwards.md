---
title: Tam formüller
source: content/C9-cryptography/07-elliptic-curves/02-eccp-edwards.md
source_hash: "92235e85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T4'ün kiriş ve teğet formüllerinin durumları vardır. Bir formül iki farklı noktayı toplar, bir başkası bir noktayı ikiye katlar, $O$ noktası ve bir $P + (-P)$ toplamı ise kendi testlerini gerektirir. Bu durumlara göre dallanan bir program her durumda farklı bir süre alabilir ve durum, gizli skalere bağlı olabilir. O zaman süreyi ölçen bir saldırgan anahtarın basamaklarını öğrenir. Bu kısım, tek bir formülün, ikiye katlamalar dâhil, her nokta ikilisini topladığı bir eğri ve aynı eğrinin, merdivenin yalnızca bir koordinat gerektirdiği ikinci bir biçimini verir.

::: definition def:eccp-edwards (Edwards eğrisi)
$p$ tek sayı olan bir asal olsun ve $d \in \mathbb{F}_p$ için $d \ne 0, 1$ olsun. Şu $E_d$ eğrisine **Edwards eğrisi** (Edwards curve) denir:
$$ x^2 + y^2 = 1 + d x^2 y^2 . $$ {#eq:eccp-edwards}
$E_d(\mathbb{F}_p)$'nin $d x_1 x_2 y_1 y_2 \ne \pm 1$ olan iki $P_1 = (x_1, y_1)$ ve $P_2 = (x_2, y_2)$ noktasının *Edwards toplamı* şudur:
$$ P_1 + P_2 = \left( \frac{x_1 y_2 + y_1 x_2}{1 + d x_1 x_2 y_1 y_2},\ \frac{y_1 y_2 - x_1 x_2}{1 - d x_1 x_2 y_1 y_2} \right) . $$ {#eq:eccp-edwards-add}
:::

$d = 0$ için denklem $x^2 + y^2 = 1$ çemberidir ve @eq:eccp-edwards-add açıların toplanmasıdır: $x = \sin \alpha$ ve $y = \cos \alpha$ ile toplam $(\sin(\alpha + \beta), \cos(\alpha + \beta))$ olur. @fig:eccp-edwards ile gösterildiği gibi Edwards eğrisi çemberi büker ve formül toplama kuralının biçimini korur. $(0, 1)$ noktası etkisiz elemandır ve $(x, y)$'nin tersi $(-x, y)$'dir (@exr:eccp-edwards-identity). Ayrı ele alınacak bir sonsuzdaki nokta yoktur ve $2P$, aynı formülle $P + P$ toplamıdır.

::: figure fig:eccp-edwards {fig=c9-eccp-edwards width=0.62}
Gerçek sayılar üzerinde $x^2 + y^2 = 1 - 30x^2y^2$ Edwards eğrisi; iki $P_1$ ve $P_2$ noktası, bunların $P_1 + P_2$ Edwards toplamı ve $(0, 1)$ etkisiz elemanı ile. Kesikli çember $d = 0$ durumudur. $d < 0$, $\mathbb{R}$ içinde bir kare olmadığından formül bütün gerçek nokta ikilileri için geçerlidir.
:::

::: theorem thm:eccp-edwards-complete (Edwards işlemi tamdır)
$p > 3$ bir asal ve $d \in \mathbb{F}_p$ kare olmayan bir eleman olsun. O zaman:

1. Bütün $P_1, P_2 \in E_d(\mathbb{F}_p)$ noktaları için $d x_1 x_2 y_1 y_2 \ne \pm 1$ olur. Demek ki @eq:eccp-edwards-add, noktalar eşit olsun ya da olmasın, her ikili için bir toplam verir.
2. Toplam $E_d$ üzerindedir ve $E_d(\mathbb{F}_p)$ bu toplama ile, etkisiz elemanı $(0, 1)$ olan ve $-(x, y) = (-x, y)$ olan değişmeli bir gruptur.
:::

::: proof
Madde 1. $\varepsilon = d x_1 x_2 y_1 y_2$'nin $1$ ya da $-1$ olduğunu varsayalım. O zaman $x_1, x_2, y_1, y_2$ sıfırdan farklıdır ve $d x_1^2 y_1^2 \cdot d x_2^2 y_2^2 = \varepsilon^2 = 1$ olur. $P_2$ için @eq:eccp-edwards ile
$$ d x_1^2 y_1^2 (x_2^2 + y_2^2) = d x_1^2 y_1^2 (1 + d x_2^2 y_2^2) = d x_1^2 y_1^2 + 1 = x_1^2 + y_1^2 , $$
olur; burada son adım, $P_1$ için @eq:eccp-edwards denklemidir. $2 \varepsilon x_1 y_1 = 2 d x_1^2 y_1^2 x_2 y_2$ olduğundan, bunu iki tarafa ekler ya da iki taraftan çıkarırız ve şunları elde ederiz:
$$ (x_1 + \varepsilon y_1)^2 = d x_1^2 y_1^2 (x_2 + y_2)^2 , \qquad (x_1 - \varepsilon y_1)^2 = d x_1^2 y_1^2 (x_2 - y_2)^2 . $$
$x_2 + y_2$ ve $x_2 - y_2$ sayılarının ikisi birden 0 değildir, çünkü toplamları olan $2x_2$ sıfırdan farklıdır. $x_2 + y_2 \ne 0$ ise birinci denklem $d = \bigl( (x_1 + \varepsilon y_1) / (x_1 y_1 (x_2 + y_2)) \bigr)^2$ verir; değilse ikincisi aynı yolla $d$'yi bir kare olarak verir. İkisi de $d$'nin seçimiyle çelişir.

Madde 2, aşağıdaki @prop:eccp-montgomery-form önermesinin 1. maddesinden çıkar. Orada, $E_d(\mathbb{F}_p)$'den bir Montgomery eğrisinin grubu üzerine birebir örten bir $\psi$ dönüşümü @eq:eccp-edwards-add işlemini o eğrinin grup işlemine taşır; bu yüzden $P_1 + P_2 = \psi^{-1}(\psi(P_1) + \psi(P_2))$, $E_d$ üzerindedir. Her grup aksiyomu $\psi^{-1}$ ile taşınır: örneğin $(P_1 + P_2) + P_3$ ve $P_1 + (P_2 + P_3)$'ün görüntüsü aynı $\psi(P_1) + \psi(P_2) + \psi(P_3)$'tür, bu yüzden eşittirler. Etkisiz eleman $\psi^{-1}(O) = (0, 1)$'dir ve $P$'nin tersi $\psi^{-1}(-\psi(P))$, yani $(-x, y)$'dir.
:::

$d$ üzerindeki varsayım gereklidir. $d$ bir kare olduğunda, @eq:eccp-edwards-add formülünün bir paydasının 0 olduğu nokta ikilileri vardır (@exr:eccp-square-d). Tek sayı olan her $p$ için kare olmayan bir $d$ vardır, çünkü $\mathbb{F}_p$'nin sıfırdan farklı elemanlarının yarısı kare değildir.

## Montgomery biçimi

Denklemi şu olan bir $M_{A,B}$ eğrisine **Montgomery eğrisi** (Montgomery curve) denir:
$$ B v^2 = u^3 + A u^2 + u , \qquad B \ne 0,\ A \ne \pm 2 . $$ {#eq:eccp-montgomery}
$u^3 + Au^2 + u = u(u^2 + Au + 1)$'in kökleri birbirinden farklıdır, çünkü $u^2 + Au + 1$'in diskriminantı $A^2 - 4 \ne 0$'dır ve bu polinom 0'da sıfır olmaz. $p > 3$ için $u = Bs - A/3$, $v = Bt$ yerine koyması, @eq:eccp-montgomery denklemini şu Weierstrass denklemine dönüştürür:
$$ t^2 = s^3 + \frac{3 - A^2}{3B^2} s + \frac{2A^3 - 9A}{27B^3} , $$
bu denklem tekil değildir, çünkü kökler birbirinden farklı kalır. Yerine koyma doğruları doğrulara götürür, bu yüzden @thm:glaw-group-law ile verilen kiriş ve teğet kuralı, sonsuzdaki $O$ noktasıyla birlikte $M_{A,B}$ üzerinde çalışır. $O$'dan farklı $P_1 \ne -P_2$ noktaları için bu kural şudur:
$$ u_3 = B\lambda^2 - A - u_1 - u_2 , \qquad v_3 = \lambda (u_1 - u_3) - v_1 , $$ {#eq:eccp-montgomery-add}
burada $u_1 \ne u_2$ için $\lambda = (v_2 - v_1)/(u_2 - u_1)$, $P_1 = P_2$ için $\lambda = (3u_1^2 + 2Au_1 + 1)/(2Bv_1)$'dir. Gerçekten $v = v_1 + \lambda(u - u_1)$ doğrusu eğriyi $u^3 + (A - B\lambda^2) u^2 + \dots = 0$ olan yerlerde keser, bu yüzden üç kökün toplamı $B\lambda^2 - A$'dır. Ayrıca $-(u, v) = (u, -v)$'dir.

::: proposition prop:eccp-montgomery-form (Edwards biçimi ve Montgomery biçimi)
$p > 3$ bir asal, $d \in \mathbb{F}_p$ kare olmayan bir eleman olsun ve $A = 2(1 + d)/(1 - d)$ ile $B = 4/(1 - d)$ koyun.

1. $\psi(0, 1) = O$, $\psi(0, -1) = (0, 0)$ ve
$$ \psi(x, y) = \left( \frac{1 + y}{1 - y},\ \frac{1 + y}{(1 - y)x} \right) \quad \text{koşul: } x \ne 0 $$ {#eq:eccp-psi}
ile verilen $\psi$ dönüşümü, $E_d(\mathbb{F}_p)$'den $M_{A,B}(\mathbb{F}_p)$ üzerine birebir örten bir dönüşümdür. Bütün $P_1, P_2 \in E_d(\mathbb{F}_p)$ için Edwards toplamı $E_d$ üzerindedir ve $\psi(P_1 + P_2) = \psi(P_1) + \psi(P_2)$ olur.
2. $M_{A,B}$'nin bir $P \ne O$ noktasının birinci koordinatı için $u(P)$ yazın. $P, Q \ne O$, $P \ne \pm Q$ ve $P - Q \ne (0, 0)$ ise şu geçerlidir:
$$ u(P + Q)\, u(P - Q) = \left( \frac{u(P) u(Q) - 1}{u(P) - u(Q)} \right)^2 . $$ {#eq:eccp-xadd}
$2P \ne O$ ise $u(2P) = (u(P)^2 - 1)^2 / \bigl( 4u(P)(u(P)^2 + Au(P) + 1) \bigr)$ olur.
:::

::: proof
Madde 1'i ispatlıyoruz; madde 2, @exr:eccp-montgomery-proof alıştırmasıdır. $x \ne 0$ olan bir $(x, y) \in E_d$ alalım. O zaman $y \ne 1$ olur, çünkü @eq:eccp-edwards içinde $y = 1$, $x^2 = dx^2$ verir. $u = (1 + y)/(1 - y)$ ve $v = u/x$ koyun. $A$ ve $B$'nin değerleriyle kısa bir hesap şunu verir:
$$ u^2 + Au + 1 = \frac{(1 + y)^2 + A(1 - y^2) + (1 - y)^2}{(1 - y)^2} = \frac{B(1 - dy^2)}{(1 - y)^2} . $$
O zaman $Bv^2 = u^3 + Au^2 + u$, $Bu/x^2 = u^2 + Au + 1$ demektir, yani $(1 + y)(1 - y) = x^2(1 - dy^2)$; bu da @eq:eccp-edwards denklemidir. Demek ki $\psi$, $M_{A,B}$ içine gider. Tersine, $M_{A,B}$'nin $u = -1$ olan bir noktası yoktur: orada $Bv^2 = A - 2 = 4d/(1 - d)$, dolayısıyla $v^2 = d$ olurdu. $(0, 0)$ da $v = 0$ olan tek noktasıdır, çünkü $u^2 + Au + 1$'in diskriminantı kare olmayan $A^2 - 4 = 16d/(1 - d)^2$'dir. Bu yüzden diğer her $(u, v)$ noktası için $u \ne 0, -1$ ve $v \ne 0$ olur ve aynı hesabın geriye doğru okunmasıyla $(x, y) = (u/v, (u - 1)/(u + 1))$, görüntüsü $(u, v)$ olan tek noktadır. Bu, $(0, \pm 1) \mapsto O, (0, 0)$ ile birlikte $\psi$'yi birebir örten yapar.

Toplamlar için $S$, $P_1 = (x_1, y_1)$ ve $P_2 = (x_2, y_2)$'nin Edwards toplamı olsun; bu toplam @thm:eccp-edwards-complete teoreminin 1. maddesi gereğince vardır. Dört durum kısadır. $P_2 = (0, 1)$ ise $S = P_1$ olur. $P_2 = (-x_1, y_1)$ ise $S = (0, (y_1^2 + x_1^2)/(1 + dx_1^2y_1^2)) = (0, 1)$ ve $\psi(P_2) = (u_1, -v_1) = -\psi(P_1)$ olur. $P_2 = (0, -1)$ ve $x_1 \ne 0$ ise $S = (-x_1, -y_1)$ ve $\psi(S) = (1/u_1, -v_1/u_1^2)$ olur; $(0, 0) + (u_1, v_1)$ için @eq:eccp-montgomery-add da $\lambda = v_1/u_1$, $u_3 = (u_1^2 + Au_1 + 1)/u_1 - A - u_1 = 1/u_1$ ve $v_3 = -v_1/u_1^2$ verir. $x_1 \ne 0$ ile $P_2 = (x_1, -y_1)$ ise $S = (0, -1)$ olur ve önceki iki durum gereğince $\psi(P_2) = \psi((-x_1, y_1) + (0, -1)) = -\psi(P_1) + (0, 0)$ olur. Formül $P_1$ ve $P_2$'ye göre simetriktir, bu yüzden $P_1 = (0, \pm 1)$ durumları aynıdır. Diğer bütün durumlarda $x_1 x_2 \ne 0$ olur, ya $P_1 = P_2$ ya da $y_1 \ne y_2$'dir ve $\psi(P_1) + \psi(P_2)$ toplamı, $v_3 \ne 0$ olan bir $(u_3, v_3)$ noktasıdır. Ayrıca $y_1 \ne 0$ alabiliriz. Gerçekten işlem iki noktaya göre simetriktir ve $y_1 = y_2 = 0$, kısa durumların kapsadığı $P_2 = (\pm x_1, 0)$'ı verir. Eğimi $E_d$'nin koordinatlarıyla yazın:
$$ \lambda = \frac{x_1 (1 - y_1)(1 + y_2) - x_2 (1 + y_1)(1 - y_2)}{2 x_1 x_2 (y_2 - y_1)} \quad (y_1 \ne y_2), $$
bunu @eq:eccp-montgomery-add içine koyun ve @eq:eccp-edwards denkleminden $d$ yerine $(x_1^2 + y_1^2 - 1)/(x_1^2 y_1^2)$ yazın. Bu yerine koymadan sonra $P_2$'nin eğri denkleminin $x_1^2 y_1^2$ katı $H = 0$ olur; burada
$$ H = x_1^2 y_1^2 (x_2^2 + y_2^2 - 1) - (x_1^2 + y_1^2 - 1)\, x_2^2 y_2^2 . $$
@eq:eccp-psi ve @eq:eccp-edwards-add ile $(U, V) = \psi(S)$ olsun. $u_3 - U$ ve $v_3 - V$ farkları $x_1, y_1, x_2, y_2$'nin rasyonel fonksiyonlarıdır. Her birini tek bir kesir olarak yazın. O zaman pay, $H$'nin bir polinom katıdır; bu yüzden iki noktamızda sıfırdır ve $\psi(S) = (u_3, v_3)$ olur. $P_1 = P_2$ olduğunda $\lambda$'nın yerini $(3u_1^2 + 2Au_1 + 1)/(2Bv_1)$ teğet eğimi alır, yalnızca $P_1$ görünür ve iki fark da rasyonel fonksiyon olarak sıfırdır. Bu açılımlar uzun ama mekaniktir. Onları bir bilgisayar cebir sistemiyle yaptık ve `examples/C9/curves/testdata/montgomery_check.py` betiği onları yineler: her payı $H$'ye böler ve kalanın 0 olduğunu kontrol eder. Bernstein ve Lange aynı karşılığı aynı durumlara ayırarak ispatlar ve onlar da genel durumları bir bilgisayar hesabına bırakır [@bernsteinlange2007, Teorem 3.2]. Demek ki $\psi^{-1}(\psi(P_1) + \psi(P_2)) = S$ olur ve bu, iki iddiayı da gösterir.
:::

Go paketi, sonraki örneğin noktalarının $1004^2$ ikilisinin hepsi için $\psi(P_1 + P_2) = \psi(P_1) + \psi(P_2)$ özdeşliğini ve aynı ikililer için @thm:eccp-edwards-complete teoreminin 1. maddesindeki ifadeyi kontrol eder.

::: example ex:eccp-edwards-table ($\mathbb{F}_{1019}$ üzerinde bir Edwards eğrisi)
$p = 1019$ alın. $p \equiv 3 \pmod 8$ olduğundan 2 sayısı bir kare değildir; $(17/1019) = 1$ olduğundan $34 = 2 \cdot 17$ de bir kare değildir. $E_{34} : x^2 + y^2 = 1 + 34x^2y^2$ eğrisinin $1004 = 4 \cdot 251$ noktası vardır. $0 \le x \le 4$ olan noktaları şunlardır:

| $x$ | 0 | 0 | 1 | 2 | 2 | 3 | 3 | 4 | 4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $y$ | 1 | 1018 | 0 | 138 | 881 | 348 | 671 | 200 | 819 |
| mertebe | 1 | 2 | 4 | 1004 | 1004 | 502 | 251 | 1004 | 1004 |

ve $x \ne 0$ olan her $(x, y)$'nin eşi $(-x, y)$'dir. Formül hiçbir durum ayrımı gerektirmez: $(2, 138) + (3, 671)$ için $dx_1x_2y_1y_2 = 789$ olur ve toplam $(642, 467)$'dir; $(3, 671) + (3, 671) = (620, 94)$'tür. $(1, 0)$ eklemek, çemberdeki gibi, $(x, y)$'yi $(y, -x)$'e dönüştürür, yani çeyrek tur döndürür.
:::

Bu eğrinin Montgomery biçiminde $\mathbb{F}_{1019}$ içinde $A = 2 \cdot 35/(-33)$ ve $B = 4/(-33)$, yani $A = -33$ ve $B = -31$ olur. Demek ki $E_{34}$, başka koordinatlarda $-31v^2 = u^3 - 33u^2 + u$ eğrisidir ve $\psi(3, 671) = (72, 24)$'tür.

## Tek koordinat üzerinde merdiven

Montgomery biçimini hızlı yapan, @prop:eccp-montgomery-form önermesinin 2. maddesidir. @alg:eccr-ladder merdiveni iki $R_0 = mP$ ve $R_1 = (m + 1)P$ noktasını tutar, bu yüzden farkları her zaman girdi olan $P$'dir. O zaman @eq:eccp-xadd, $u(R_0 + R_1)$'i yalnızca $u(R_0)$, $u(R_1)$ ve $u(P)$'den verir; ikinci formül de $u(2R_0)$ ve $u(2R_1)$'i verir. $v$ koordinatı hiç gerekmez. Ters almalardan kaçınmak için $u = X/Z$ yazılır ve $(X : Z)$ ikilisi tutulur:
$$ X_{2} = (X^2 - Z^2)^2, \quad Z_{2} = 4XZ(X^2 + AXZ + Z^2) , $$ {#eq:eccp-xdbl}
$$ X_{+} = \bigl( (X_0 - Z_0)(X_1 + Z_1) + (X_0 + Z_0)(X_1 - Z_1) \bigr)^2, \quad Z_{+} = u(P) \bigl( (X_0 - Z_0)(X_1 + Z_1) - (X_0 + Z_0)(X_1 - Z_1) \bigr)^2 . $$ {#eq:eccp-xadd-proj}
@eq:eccp-xadd-proj içindeki toplam ve fark $2(X_0X_1 - Z_0Z_1)$ ve $2(X_0Z_1 - Z_0X_1)$'dir, bu yüzden $X_+/Z_+$, @eq:eccp-xadd eşitliğinin $u(R_0 + R_1)$ için çözülmüş hâlidir. $O$ noktası $(1 : 0)$'dır ve basamak ne olursa olsun merdivenin her adımı aynı cisim işlemlerini yapar. Bir nokta ile tersinin $u$'su aynıdır, bu yüzden merdiven $u(nP)$'yi hesaplar; bir değişimin gerektirdiği de yalnızca budur. @fig:eccp-ladder, @ex:eccp-edwards-table içindeki eğri üzerinde $n = 11$'i izler.

::: figure fig:eccp-ladder {fig=c9-eccp-ladder width=0.9}
$\mathbb{F}_{1019}$ üzerinde $-31v^2 = u^3 - 33u^2 + u$ eğrisinde, $u(P) = 72$ olan $P$'den başlayarak $n = 11 = 1011_2$ için merdiven. Her sütun, bir basamaktan sonraki $u(R_0)$ ve $u(R_1)$ değerlerini gösterir: $(1, 2)$, $(2, 3)$, $(5, 6)$ ve $(11, 12)$ katları için $(72, 503)$, $(503, 310)$, $(962, 544)$ ve $(1005, 47)$. $R_1 - R_0$ farkı her sütunda $P$'dir; @eq:eccp-xadd eşitliğinin gerektirdiği de budur.
:::

```go file=examples/C9/curves/edwards.go region=xladder
// XLadder is u(nP) from u = u(P) by the ladder on one coordinate. The
// registers hold R0 = mP and R1 = (m+1)P as pairs (X : Z), and every digit
// costs one doubling and one addition. It returns ok = false if nP = O.
func (M Montgomery) XLadder(n, u int64) (un int64, ok bool) {
    p, a := M.P, M.A
    dbl := func(x, z int64) (int64, int64) {
        s, t := Mod(x*x-z*z, p), Mod(x*x+a*x%p*z+z*z, p)
        return s * s % p, 4 * x % p * z % p * t % p
    }
    add := func(x0, z0, x1, z1 int64) (int64, int64) {
        f := Mod(x0-z0, p) * Mod(x1+z1, p) % p
        g := Mod(x0+z0, p) * Mod(x1-z1, p) % p
        return (f + g) * (f + g) % p, u * Mod(f-g, p) % p * Mod(f-g, p) % p
    }
    x0, z0, x1, z1 := int64(1), int64(0), Mod(u, p), int64(1)
    for i := 62; i >= 0; i-- {
        if n>>uint(i)&1 == 0 {
            x1, z1 = add(x0, z0, x1, z1)
            x0, z0 = dbl(x0, z0)
        } else {
            x0, z0 = add(x0, z0, x1, z1)
            x1, z1 = dbl(x1, z1)
        }
    }
    if z0 == 0 {
        return 0, false
    }
    return x0 * Inv(z0, p) % p, true
}
```

Curve25519, $p = 2^{255} - 19$ olmak üzere $\mathbb{F}_p$ üzerindeki $v^2 = u^3 + 486662u^2 + u$ Montgomery eğrisidir ve X25519 değişimi bu merdiveni $u$ üzerinde çalıştırır [@bernstein2006]. NIST onu ve $d = -121\,665/121\,666$ olmak üzere $-x^2 + y^2 = 1 + dx^2y^2$ denklemli bükülmüş Edwards eğrisi Edwards25519'u, 128 bit güvenlikli eğriler olarak listeler [@sp800186, Tablo 1]. Standart, birini ötekine @eq:eccp-psi formülleriyle, ikinci koordinatta $\alpha^2 = -486\,664$ olan sabit bir $\alpha$ çarpanıyla götürür, çünkü $x^2$'nin katsayısı burada 1 değil $-1$'dir [@sp800186, Ek B.1]. Ayrıca $d$'nin bir kare olmadığını belirtir [@sp800186, Kısım 3.2.3.1]. Edwards25519, Bölüm 8'in kurduğu EdDSA imza şemasının eğrisidir.

Bir programın işlemlerinin sırası ve bellek erişimlerinin adresleri gizli verilere bağlı değilse program, kriptografi anlamında sabit süreli olur. O zaman süre, anahtar hakkında hiçbir bilgi vermez. Tam bir formül, grup işleminin durumlarına göre dallanmaları kaldırır. Merdiven, program $R_0$ ile $R_1$'in yerini bir `if` ile değil de maskeler üzerinde aritmetikle değiştiriyorsa, basamağa göre dallanmayı kaldırır. Cisim aritmetiği de, örneğin $p$ modülüne indirgemede, dallanmalardan kaçınmalıdır. Bu bölümün oyuncak kodu sabit süreli değildir. Gerçek kullanım için Go'nun `crypto/ecdh` paketi X25519'u sağlar.

::: pitfall pit:eccp-ladder-twist (Merdiven her $u$'yu kabul eder)
Merdiven $v$'yi hiç kullanmaz, bu yüzden $u^3 + Au^2 + u$'nun $B$'ye bölümünün bir kare olduğunu hiç kontrol etmez. $u$ değerlerinin yaklaşık yarısı için bu bir kare değildir ve o zaman $u$, kuadratik burgunun, yani $B'/B$ kare olmayan bir eleman olmak üzere $B'v^2 = u^3 + Au^2 + u$ eğrisinin bir noktasına aittir. Merdiven, uyarı vermeden burgu üzerinde $u(nP)$'yi hesaplar. Bu yüzden, burgusunun mertebesi bir asalın 4 katı olan Curve25519'daki gibi [@sp800186, Kısım 3.2.2.1], burgunun mertebesinin de büyük bir asal çarpanı olmalıdır. @sec:eccp-opening, aksi hâlde neyin ters gittiğini gösterir.
:::

::: check chk:eccp-edwards
1. $(1, 0)$'ın her Edwards eğrisi üzerinde olduğunu gösterin ve @eq:eccp-edwards-add ile $2(1, 0)$ ve $4(1, 0)$'ı hesaplayın.
2. $\mathbb{F}_{1019}$ üzerindeki $E_{34}$'te neden hiçbir noktada $y = 1$ ve $x \ne 0$ olamaz?
3. 255 bitlik bir skaler için merdiven, @eq:eccp-xdbl ve @eq:eccp-xadd-proj ile verilen kaç ikiye katlama ve kaç toplama yapar?
:::
