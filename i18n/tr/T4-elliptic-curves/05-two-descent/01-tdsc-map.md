---
title: İniş dönüşümü
source: content/T4-elliptic-curves/05-two-descent/01-tdsc-map.md
source_hash: "72b24f04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir noktanın iki katını almak kolaydır. Yarısını almak ise zor yöndür: $P$ verilmişken $2Q = P$ olacak şekilde bir rasyonel $Q$ var mı? Bu kısımda, bu soruyu karekökten başka bir şey kullanmadan yanıtlayan bir dönüşüm kuruyoruz.

## Kare sınıfları

$K$, $2 \neq 0$ olan bir cisim olsun. $K^\times$ içindeki kareler bir $K^{\times 2}$ alt grubu oluşturur ve $K^\times/K^{\times 2}$ kare sınıflarının grubudur. Bu grubun her elemanının mertebesi 1 ya da 2'dir. Bir sınıfı üyelerinden biriyle yazarız. Bu yüzden $K^\times/K^{\times 2}$ içinde $a = b$ olması, $a/b$ sayısının bir kare olması demektir.

$\mathbb{Q}$ üzerinde her sınıfta karesiz olan tek bir tam sayı vardır. Bir $a = \pm \prod p^{v_p(a)}$ rasyonel sayısı, $v_p(a)$ değeri tek sayı olan asallar üzerinden alınan $\pm \prod p$ çarpımının sınıfındadır. Böylece $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ içinde $12 = 3$, $-18 = -2$ ve $25/4 = 1$ olur. $\mathbb{R}$ üzerinde iki sınıf vardır: $1$ ve $-1$ işaretleri.

## Dönüşüm

Bundan sonra $E$,
$$ y^2 = f(x) = (x - e_1)(x - e_2)(x - e_3) $$ {#eq:tdsc-full-two}
eğrisidir; burada $e_1$, $e_2$, $e_3$, $K$'nin farklı elemanlarıdır. Mertebesi 2 olan noktaları @prop:tors-order-two gereğince $T_i = (e_i, 0)$ noktalarıdır ve hepsi $E(K)$ içindedir. $x$'i kaydırmak bunu kısa biçime çevirir. Grup işlemi (@def:glaw-group) her iki biçimde de kiriş-teğet kuralıdır.

::: definition def:tdsc-descent-map (İniş dönüşümü)
$i = 1, 2, 3$ için $\phi_i : E(K) \to K^\times/K^{\times 2}$ dönüşümünü $\phi_i(O) = 1$ ve
$$ \phi_i(x, y) = x - e_i \quad \text{eğer } x \neq e_i , \qquad \phi_i(T_i) = (e_i - e_j)(e_i - e_k) , $$
olarak tanımlayın; burada $\{i, j, k\} = \{1, 2, 3\}$. $E$'nin iniş dönüşümü şudur:
$$ \delta = (\phi_1, \phi_2) : E(K) \to (K^\times/K^{\times 2})^2 . $$
:::

$T_i$ noktasındaki değer tuhaf görünür ama zorunludur. Mertebesi 2 olmayan bir $P = (x, y)$ için $\phi_1(P)\phi_2(P)\phi_3(P) = f(x) = y^2$ olur ve bu, 1 sınıfıdır. $T_1$ noktasındaki değer bu kuralı koruyan değerdir: $\phi_1(T_1) = (e_1 - e_2)(e_1 - e_3)$ ile $(e_1 - e_2)(e_1 - e_3)$ çarpımı bir karedir. Böylece $E(K)$ üzerinde her yerde $\phi_3 = \phi_1\phi_2$ olur ve $\delta$, $\phi_3$'ü dışarıda bırakmakla hiçbir şey kaybetmez.

Başlangıçtaki eğri $y^2 = x^3 - 36x$ için $e_1 = 0$, $e_2 = 6$ ve $e_3 = -6$ alın. O zaman
$$ \delta(T_1) = (-36, -6) = (-1, -6) , \quad \delta(T_2) = (6, 72) = (6, 2) , \quad \delta(T_3) = (-6, -12) = (-6, -3) , $$
ve $\delta(-3, 9) = (-3, -9) = (-3, -1)$ olur. $2P = (25/4, -35/8)$ noktası için $\delta(2P) = (25/4, 1/4) = (1, 1)$ çıkar. Bu bir rastlantı değildir.

::: theorem thm:tdsc-descent-hom (İniş dönüşümü bir homomorfizmadır)
$K$, $2 \neq 0$ olan bir cisim olsun ve $E$, $K$ üzerinde @eq:tdsc-full-two eğrisi olsun. O zaman $\delta$ bir grup homomorfizmasıdır ve çekirdeği $2E(K)$'dir. Dolayısıyla $\delta$, birebir bir $E(K)/2E(K) \to (K^\times/K^{\times 2})^2$ homomorfizması doğurur.
:::

::: proof
*Homomorfizma.* Simetri gereği $\phi = \phi_1$ için göstermek yeterlidir. $\phi(-P) = \phi(P)$ olduğundan ve her sınıfın mertebesi en çok 2 olduğundan, şunu göstermek yeterlidir:
$$ \phi(P_1)\phi(P_2)\phi(P_3) = 1 \quad \text{şu durumda: } P_1 + P_2 + P_3 = O . $$
O zaman $\phi(P_1 + P_2) = \phi(-P_3) = \phi(P_3) = \phi(P_1)\phi(P_2)$ olur. Toplamı $O$ olan üç nokta, $P + Q = -(P * Q)$ olduğundan, katlılıklarıyla birlikte $E$ üzerindeki bir doğrunun üç noktasıdır.

Noktalardan biri $O$ ise diğer ikisi $P$ ve $-P$ olur ve çarpım $\phi(P)^2 = 1$ eder. Aksi hâlde doğru $y = \lambda x + \nu$ olur ve bu doğrunun noktalarının $x_1$, $x_2$, $x_3$ $x$-koordinatları için şu eşitlik geçerlidir:
$$ f(x) - (\lambda x + \nu)^2 = (x - x_1)(x - x_2)(x - x_3) . $$
Önce hiçbir $P_i$ noktasının $T_1$ olmadığını varsayın. O zaman hiçbir $x_i$ sayısı $e_1$ değildir ve $x = e_1$ için $(x_1 - e_1)(x_2 - e_1)(x_3 - e_1) = (\lambda e_1 + \nu)^2$ olur. Sol taraf 0 değildir, dolayısıyla bu sıfırdan farklı bir karedir.

Şimdi $P_3 = T_1$ olsun. $T_1$ noktasından geçen düşey olmayan bir doğru $E$ ile orada yalnızca bir kez kesişir, bu yüzden $P_1, P_2 \neq T_1$ olur. Şimdi $\lambda e_1 + \nu = 0$ olur ve $x - e_1$ ile bölmek şunu verir:
$$ (x - e_2)(x - e_3) - \lambda^2(x - e_1) = (x - x_1)(x - x_2) . $$
$x = e_1$ için bu, $(e_1 - e_2)(e_1 - e_3) = (x_1 - e_1)(x_2 - e_1)$ olur ve bu da $\phi(P_1)\phi(P_2) = \phi(T_1)$ demektir. Yani üç sınıfın çarpımı $\phi(T_1)^2 = 1$ olur.

*Çekirdek.* $P = 2Q$ ise $\delta(P) = \delta(Q)^2 = (1, 1)$ olur. Tersine, $P = (x, y)$ için $\delta(P) = (1, 1)$ olsun. O zaman $\phi_1$, $\phi_2$ ve $\phi_3 = \phi_1\phi_2$, $P$ noktasında birer karedir. Dolayısıyla $x - e_i = r_i^2$ olacak şekilde $r_1, r_2, r_3 \in K$ vardır. $P = T_i$ ise $r_i = 0$ alın ve $r_j^2 = e_i - e_j$, $r_k^2 = e_i - e_k$ olacak şekilde $r_j, r_k$ alın. Bunlar karedir, çünkü $\phi_i(T_i)$ ve $\phi_j(T_i)$ karedir. $r_i^2$ sayıları farklıdır, dolayısıyla $r_i$ sayıları da farklıdır.

$2Q = \pm P$ olan bir $Q = (x', y')$ noktasındaki $y = \lambda x + \nu$ teğet doğrusunu arıyoruz. $\lambda$, $\nu$, $x'$ bilinmeyenlerinde
$$ \lambda e_i + \nu + r_i x' = r_i e_i , \qquad i = 1, 2, 3 , $$
doğrusal sistemini ele alın. $e_i = x - r_i^2$ olduğundan, Vandermonde gereğince determinantı $\pm (r_1 - r_2)(r_1 - r_3)(r_2 - r_3) \neq 0$ olur. $(\lambda, \nu, x')$ çözüm olsun ve şunu tanımlayın:
$$ h(X) = f(X) - (\lambda X + \nu)^2 - (X - x')^2(X - x) . $$
Üçüncü dereceden terimler sadeleşir, dolayısıyla $h$'nin derecesi en çok 2'dir. $X = e_i$ için sistem $\lambda e_i + \nu = r_i(e_i - x')$ verir ve $e_i - x = -r_i^2$ olur. Böylece $h(e_i) = -r_i^2(e_i - x')^2 + r_i^2(e_i - x')^2 = 0$ çıkar. Derecesi en çok 2 olan ve üç kökü bulunan bir polinom 0'dır.

Demek ki $f(X) - (\lambda X + \nu)^2 = (X - x')^2(X - x)$ olur. $y' = \lambda x' + \nu$ ve $Q = (x', y')$ alın. O zaman $Q \in E(K)$ olur ve doğru $E$ ile $Q$ noktasında 2 katlılıkla ve $R = (x, \lambda x + \nu)$ noktasında kesişir. $(\lambda x + \nu)^2 = f(x) = y^2$ olduğundan $R = P$ ya da $R = -P$ olur. $2Q + R = O$ eşitliğinden $P = 2(\pm Q)$ buluruz, yani $P \in 2E(K)$.
:::

Çekirdek ispatı yapıcıdır. $r_i$ karekökleri bilindiğinde, $3 \times 3$ boyutunda bir doğrusal sistemi çözerek $P$'nin yarısını bulur. @fig:tdsc-map, dönüşümü $y^2 = x^3 - 36x$ üzerinde gösteriyor.

::: figure fig:tdsc-map {fig=t4-tdsc-map width=0.95}
$y^2 = x^3 - 36x$ eğrisinin iniş dönüşümü. Solda: $T_1$, $T_2$, $T_3$ ve $P = (-3, 9)$ noktaları, $2P$ ve $P + T_1$ ile birlikte. Sağda: bu noktalar ve $O$, her birinin karesiz tam sayı ikilileri arasındaki görüntüsüyle. $2E(\mathbb{Q})$ içindeki $O$ ve $2P$ noktalarının ikisi de $(1, 1)$ üzerine düşer. $P + T_1$ ise $P$ ile $T_1$ görüntülerinin çarpımı olan $(3, 6)$ üzerine düşer.
:::

$\delta$ dönüşümü, başladığımız noktanın 2'nin hangi katı olduğunu unutur ve gerisini korur. Rank için gereken bu kadarıdır. Teorem $2 \neq 0$ olan her $K$ cismi üzerinde geçerlidir ve @sec:tdsc-local onu $K = \mathbb{R}$ ve $K = \mathbb{Q}_p$ için de kullanır.

::: check chk:tdsc-map
1. $-12$, $50$ ve $-1/8$ sayılarını $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ içinde karesiz tam sayılar olarak yazın.
2. $y^2 = x^3 - 36x$ üzerinde $\delta(T_1 + T_2)$ değerini iki yolla hesaplayın: $T_1 + T_2 = T_3$ eşitliğinden ve $\delta(T_1)\delta(T_2)$ olarak.
3. $P$ yerine $-P$ alındığında $\delta(P)$ neden değişmez?
:::
