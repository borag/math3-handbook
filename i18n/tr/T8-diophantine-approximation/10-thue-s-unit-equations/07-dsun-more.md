---
title: Daha çok toplanan
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/07-dsun-more.md
source_hash: "db5c4d2f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n \geq 3$ için $x_1 + \dots + x_n = 1$ denkleminin ucuz bir nedenle sonsuz sayıda çözümü olabilir: her $x$ $S$-birimi için $x + (-x) + 1 = 1$ olur. Bu yüzden bir parçası sıfır olan toplamları dışarıda bırakırız.

::: definition def:dsun-nondegenerate (Dejenere olmayan çözüm)
$a_1x_1 + \dots + a_nx_n = 1$ denkleminin $S$-birimlerdeki bir $(x_1, \dots, x_n)$ çözümü verilsin. Boş olmayan her $I \subseteq \{1, \dots, n\}$ için $\sum_{i\in I}a_ix_i \neq 0$ ise bu çözüme **dejenere olmayan çözüm** (nondegenerate solution) denir.
:::

::: theorem thm:dsun-many (S-birimlerin toplamları) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
@thm:dsub-p-adic doğru olsun. $K$ bir sayı cismi, $S$, $\mathcal{O}_K$ halkasının sıfırdan farklı asal ideallerinin sonlu bir kümesi, $n \geq 1$ ve $a_1, \dots, a_n \in K^\times$ olsun. O zaman $a_1x_1 + \dots + a_nx_n = 1$ denkleminin $K$'nin $S$-birimlerinde yalnızca sonlu sayıda dejenere olmayan çözümü vardır.
:::

İspatın planı şudur: her yerde en büyük terimin yerine toplamı koyarız, toplam ise $1$'dir. Bu, doğrusal formların bir çarpımını küçük yapar ve alt uzay teoremi bir doğrusal bağıntı verir, bu bağıntı da bir değişkeni ortadan kaldırır.

::: proof
Bütün $S$ ve bütün $a_i$ için aynı anda, $n$ üzerinde tümevarım kullanırız. $n = 1$ için bir çözüm vardır. $n \geq 2$ olsun. $S$'yi bütün $a_i$ sayıları $S$-birim olana kadar büyütebilir, sonra $a_ix_i$ yerine $x_i$ koyabiliriz. Öyleyse bütün $a_i = 1$ olsun.

*Bir bağıntı.* $x = (x_1, \dots, x_n)$ bir çözüm olsun. Her $v \in M_S$ için $\lvert x_{i(v)}\rvert_v = \max_i\lvert x_i\rvert_v$ olan bir $i(v)$ indisi seçin. Sonlu sayıda $v \mapsto i(v)$ fonksiyonu vardır, bu yüzden birini sabit tutarız. $i \neq i(v)$ için $L_{iv} = X_i$ formlarını ve $L_{i(v)v} = X_1 + \dots + X_n$ formunu alın. Bunlar her $v$ için doğrusal bağımsızdır ve sonuncusunun $x$'teki değeri $1$'dir. Çarpım formülü gereğince her $i$ için $\prod_{v\in M_S}\lvert x_i\rvert_v = 1$ olur ve böylece şunu buluruz:
$$ \prod_{v\in M_S}\prod_{i=1}^n\lvert L_{iv}(x)\rvert_v = \prod_{v\in M_S}\frac{1}{\max_i\lvert x_i\rvert_v} = H(x)^{-1} , $$
çünkü $M_S$ dışında $\lvert x_i\rvert_v = 1$ olur. $H(x)$ için bir sınır bütün $x_i/x_1$ oranlarının yüksekliklerini sınırlar, bu yüzden @thm:dbak-northcott gereğince geriye sonlu sayıda $(x_1 : \dots : x_n)$ noktası bırakır ve o zaman $1$ olan toplam $x$'i belirler. Dolayısıyla sonlu sayıda çözüm dışında bütün çözümler için $H(x) > 1$ olur. Bunlar için $H(x)^{-1} < H(x)^{-1/2}$ olur ve @thm:dsub-p-adic, $n \geq 2$ ve $\delta = \frac12$ ile uygulanır. Demek ki sonlu sayıda çözüm dışında bütün çözümler, $K^n$'nin sonlu sayıda öz alt uzayında bulunur.

*Bir değişken sonlu sayıda değer alır.* Sabit bir $\sum_{i\in J}c_ix_i = 0$ bağıntısını sağlayan çözümleri ele alalım; burada bütün $c_i \neq 0$ ve $J \neq \emptyset$ olsun. Bir $k \in J$ seçin ve $x_k$'yi yok edin. Bu, sabit $b_i \in K$ sayılarıyla $\sum_{i\neq k}b_ix_i = 1$ eşitliğini verir. Her çözüm için bu toplamdan önce $b_i = 0$ olan terimleri, sonra da toplamı $0$ olan en büyük bir terim kümesini çıkarın. Geriye kalan, indis kümesi $I \neq \emptyset$ olan ve en çok $n - 1$ terimli bir denklemin dejenere olmayan bir çözümüdür. Sonlu sayıda $I$ kümesi vardır ve tümevarım gereğince $(x_i)_{i\in I}$ sonlu sayıda değer alır. Böylece çözümlerin her biri için en az bir $x_j$ koordinatı sonlu bir $\Phi$ kümesindedir.

*Son adım.* $j$'yi ve $x_j = \varphi \in \Phi$ değerini sabit tutalım. Öteki terimlerin toplamı $1 - \varphi$ olur ve çözüm dejenere olmadığı için bu toplam $0$ değildir. Demek ki $\sum_{i\neq j}\frac{1}{1-\varphi}x_i = 1$, $n - 1$ terimli dejenere olmayan bir çözümdür ve tümevarım gereğince bunlardan sonlu sayıda vardır.
:::

Teorem $n \geq 3$ için etkin değildir, çünkü alt uzay teoremi etkin değildir. Dejenere olmayan çözümlerin sayısının, yalnızca $n$'ye ve grubun rankına bağlı bir sınırı vardır [@evertseschlickeweischmidt2002].

*Sıfır olan kısmi toplamlar.* $x_1 + \dots + x_n = 1$ denkleminin her çözümü, toplamı $1$ olan dejenere olmayan bir parçaya ve toplamı $0$ olan minimal bloklara ayrılır. Bir blokta terimlerin oranları, yine teorem gereğince, sonlu sayıda değer alır. Böylece çözümler sonlu sayıda ailede bulunur ve her ailede her blok için bir serbest $S$-birim vardır.

## İndirgeme bağıntılarının sıfırları

::: corollary cor:dsun-recurrence (Bir doğrusal indirgeme bağıntısının sıfırları) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
@thm:dsub-p-adic doğru olsun. $m \geq 0$ için $u_m = c_1\alpha_1^m + \dots + c_k\alpha_k^m$ olsun; burada $k \geq 1$, $c_i$ sayıları sıfırdan farklı cebirsel sayılar ve $\alpha_i$ sayıları, $i \neq j$ olan hiçbir $\alpha_i/\alpha_j$ oranı birim kök olmayacak şekilde sıfırdan farklı cebirsel sayılar olsun. O zaman yalnızca sonlu sayıda $m$ için $u_m = 0$ olur.
:::

::: proof
$k = 1$ için $u_m = c_1\alpha_1^m$ hiçbir zaman $0$ olmaz. $k \geq 2$ olsun ve $K$ bütün $c_i$ ve $\alpha_i$ sayılarını içersin. $S$'yi bunların hepsi $S$-birim olacak şekilde seçin. $u_m = 0$ ise $\sum_{i<k}(-c_i/c_k)(\alpha_i/\alpha_k)^m = 1$ olur. Toplamı $0$ olan en büyük bir terim kümesini çıkarın. @thm:dsun-many gereğince kalan terimlerin $(\alpha_i/\alpha_k)^m$ kuvvetleri sonlu sayıda değer alır. En az bir terim kalır ve $\alpha_i/\alpha_k$ bir birim kök olmadığı için her değer en çok bir $m$ için ortaya çıkar.
:::

$s_k \neq 0$ olan ve karakteristik polinomunun kökleri basit olan bir $u_{m+k} = s_1u_{m+k-1} + \dots + s_ku_m$ indirgeme bağıntısı, $c_i = 0$ olan kökleri attıktan sonra bu biçimdedir (@prop:eig-recurrence). $u_0 = 0$ ve $u_1 = 1$ ile $u_{m+2} = u_{m+1} - 2u_m$ için sıfırlar sonlu sayıdadır, çünkü köklerin $\frac{1 + \sqrt{-7}}{1 - \sqrt{-7}} = \frac{-3 + \sqrt{-7}}{4}$ oranı bir cebirsel tam sayı değildir. Oranlar hakkındaki varsayım gereklidir: $1^m + (-1)^m$ her tek $m$ sayısı için $0$ olur. Skolem, Mahler ve Lech teoremi gereğince bir doğrusal indirgeme bağıntısının sıfırları her zaman sonlu bir küme ile sonlu sayıda aritmetik diziden oluşur. Skolem bunu $\mathbb{Q}$ üzerinde $p$-adik serilerle ispatladı [@skolem1934].

::: check chk:dsun-more
1. $(2, -1, 3, -3)$, $x_1 + x_2 + x_3 + x_4 = 1$ denkleminin dejenere olmayan bir çözümü müdür?
2. @thm:dsun-many için verilen ispat, $n = 3$ iken $i(v) = 1$ olan bir $v$ yerinde hangi koordinat formlarını kullanır?
3. Fibonacci sayıları için $\alpha_1/\alpha_2 = -\frac{3 + \sqrt5}{2}$ olur. Bu neden bir birim kök değildir?
:::
