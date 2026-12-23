---
title: Genel durumda kapalı fonksiyon teoremi
source: content/N2-multivariable-calculus/08-inverse-implicit/05-inv-implicit.md
source_hash: "5b6a0297"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ bilinmeyenli $m$ denklemden oluşan bir sistem, $m < n$ ise genellikle $n - m$ bilinmeyeni serbest bırakır ve diğer $m$ bilinmeyeni belirler. $A\mathbf{u} + B\mathbf{w} = \mathbf{c}$ biçimindeki doğrusal bir sistemde, $\mathbf{u}$ $\mathbb{R}^{n-m}$ içinde, $\mathbf{w}$ $\mathbb{R}^m$ içinde ve $B$ tersinir bir $m \times m$ matris iken, bu kesin olarak geçerlidir: her $\mathbf{u}$ için tek bir $\mathbf{w}$ vardır, yani $\mathbf{w} = B^{-1}(\mathbf{c} - A\mathbf{u})$. Kapalı fonksiyon teoremi, doğrusal olmayan bir sistemin, Jacobi matrisinin $B$ bloğu tersinir olduğunda bir noktanın yakınında aynı biçimde davrandığını söyler.

## Gösterim

$U \subseteq \mathbb{R}^n$ açık olsun ve $1 \le m < n$ için $\mathbf{F} \colon U \to \mathbb{R}^m$ olsun. $\mathbb{R}^n$ içindeki her noktayı $\mathbf{x} = (\mathbf{u}, \mathbf{w})$ biçiminde ayırırız: ilk $n - m$ koordinat $\mathbf{u}$ içinde, son $m$ koordinat $\mathbf{w}$ içindedir. $\mathbf{F}$'nin bir noktadaki Jacobi matrisi de aynı biçimde iki bloğa ayrılır:
$$ D\mathbf{F}(\mathbf{x}) = \begin{bmatrix} A(\mathbf{x}) & B(\mathbf{x}) \end{bmatrix} , $$
Burada $A(\mathbf{x})$, $\mathbf{u}$'nun koordinatlarına göre alınan kısmi türevlerden oluşan $m \times (n - m)$ matristir. $B(\mathbf{x})$ ise $\mathbf{w}$'nin koordinatlarına göre alınan kısmi türevlerden oluşan $m \times m$ matristir. $m = 1$ ve $n = 2$ için $A = F_x$ ve $B = F_y$ olur. $B \ne 0$ koşulu da @thm:implicit-function-two-variables teoremindeki $F_y \ne 0$ koşuludur.

## Teorem

::: theorem thm:implicit-function (Kapalı fonksiyon teoremi)
$U \subseteq \mathbb{R}^n$ açık olsun, $1 \le m < n$ için $\mathbf{F} \colon U \to \mathbb{R}^m$ $C^1$ sınıfından olsun, $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$, $U$'nun bir noktası olsun ve $\mathbf{c} = \mathbf{F}(\mathbf{a})$ olsun. $D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} A & B \end{bmatrix}$ olarak yukarıdaki gibi yazılsın ve $m \times m$ boyutlu $B$ matrisi tersinir olsun. O zaman $\mathbf{b} \in V$ olacak biçimde $\mathbb{R}^{n-m}$ içinde bir açık $V$ kümesi, $\mathbf{a} \in W$ olacak biçimde bir açık $W \subseteq U$ kümesi ve $\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$ koşulunu sağlayan $C^1$ sınıfından bir $\boldsymbol{\varphi} \colon V \to \mathbb{R}^m$ dönüşümü vardır öyle ki şu eşitlik sağlanır:
$$ \{ \mathbf{x} \in W : \mathbf{F}(\mathbf{x}) = \mathbf{c} \} = \{ (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) : \mathbf{u} \in V \} . $$ {#eq:inv-implicit-graph}
$V$ içindeki her $\mathbf{u}$ için $B(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ bloğu tersinirdir ve
$$ D\boldsymbol{\varphi}(\mathbf{u}) = -B\big(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})\big)^{-1} A\big(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})\big) , \qquad \text{özel olarak} \qquad D\boldsymbol{\varphi}(\mathbf{b}) = -B^{-1} A . $$ {#eq:inv-implicit-jacobian}
$\mathbf{F}$ $C^k$ sınıfındansa $\boldsymbol{\varphi}$ da $C^k$ sınıfındandır.
:::

::: lean thm:implicit-function
:::

İspatın fikri, sistemde denklem sayısı bilinmeyen sayısına eşit olsun diye sisteme $n - m$ denklem eklemek ve sonra ters fonksiyon teoremini kullanmaktır. Eklenen denklemler $\mathbf{u}$'nun olduğu gibi kaldığını söyler.

::: proof
$\mathbf{G} \colon U \to \mathbb{R}^n$ dönüşümünü $\mathbf{G}(\mathbf{u}, \mathbf{w}) = \big(\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w})\big)$ ile tanımlayın. Bu dönüşüm $C^1$ sınıfındandır ve Jacobi matrisi şu blok biçimindedir:
$$ D\mathbf{G}(\mathbf{x}) = \begin{bmatrix} I & 0 \\ A(\mathbf{x}) & B(\mathbf{x}) \end{bmatrix} , $$
Sol üst köşede $(n - m) \times (n - m)$ boyutlu $I$ birim matrisi bulunur.

*$D\mathbf{G}(\mathbf{x})$ matrisi ancak ve ancak $B(\mathbf{x})$ tersinir ise tersinirdir.* $D\mathbf{G}(\mathbf{x})(\mathbf{p}, \mathbf{q}) = \big(\mathbf{p}, A(\mathbf{x})\mathbf{p} + B(\mathbf{x})\mathbf{q}\big)$ olur. $B(\mathbf{x})$ tersinirse ve bu ifade sıfırsa $\mathbf{p} = \mathbf{0}$ olur, dolayısıyla $B(\mathbf{x})\mathbf{q} = \mathbf{0}$ ve $\mathbf{q} = \mathbf{0}$ çıkar. $\mathbf{q} \ne \mathbf{0}$ için $B(\mathbf{x})\mathbf{q} = \mathbf{0}$ ise $D\mathbf{G}(\mathbf{x})(\mathbf{0}, \mathbf{q}) = \mathbf{0}$ olur. Her iki durumda da @thm:invertible-matrix iddiayı verir.

*Yerel ters.* $\mathbf{a}$ noktasında $B$ bloğu tersinirdir, bu yüzden $D\mathbf{G}(\mathbf{a})$ tersinirdir. Ters fonksiyon teoremine (@thm:inverse-function) göre $\mathbf{a} \in W$ olacak biçimde bir açık $W \subseteq U$ kümesi ve $\mathbf{G}(\mathbf{a}) = (\mathbf{b}, \mathbf{c}) \in W'$ olacak biçimde $\mathbb{R}^n$ içinde bir açık $W'$ kümesi vardır ve $\mathbf{G}$, $W$'yi $W'$ üzerine birebir gönderir. $\mathbf{H} \colon W' \to W$ ters dönüşümü $C^1$ sınıfındandır. $\mathbf{G}$ dönüşümü ilk $n - m$ koordinatı değiştirmez, dolayısıyla $\mathbf{H}$ de değiştirmez: $\mathbf{H}(\mathbf{v}, \mathbf{z}) = (\mathbf{u}, \mathbf{w})$ ise $(\mathbf{v}, \mathbf{z}) = \mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$ olur, yani $\mathbf{u} = \mathbf{v}$ çıkar. Böylece $\mathbf{H}$'nin son $m$ bileşeni olan, $C^1$ sınıfından bir $\mathbf{h} \colon W' \to \mathbb{R}^m$ dönüşümü için $\mathbf{H}(\mathbf{v}, \mathbf{z}) = (\mathbf{v}, \mathbf{h}(\mathbf{v}, \mathbf{z}))$ olur.

*Kapalı fonksiyon.* $V = \{\mathbf{u} \in \mathbb{R}^{n-m} : (\mathbf{u}, \mathbf{c}) \in W'\}$ olsun. Bu küme, açık $W'$ kümesinin $\mathbf{u} \mapsto (\mathbf{u}, \mathbf{c})$ sürekli dönüşümü altındaki ters görüntüsüdür. Bu yüzden açıktır (@prop:top-preimages) ve $\mathbf{b}$'yi içerir. $V$ içindeki $\mathbf{u}$ için $\boldsymbol{\varphi}(\mathbf{u}) = \mathbf{h}(\mathbf{u}, \mathbf{c})$ alın. Bu dönüşüm zincir kuralına göre $C^1$ sınıfındandır ve $\mathbf{H}(\mathbf{b}, \mathbf{c}) = \mathbf{a}$ olduğundan $\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$ olur.

*@eq:inv-implicit-graph eşitliğindeki iki küme aynıdır.* $\mathbf{u} \in V$ olsun. O zaman $(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{H}(\mathbf{u}, \mathbf{c})$ noktası $W$ içindedir ve $\mathbf{G}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = (\mathbf{u}, \mathbf{c})$ olur, yani $\mathbf{F}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$ çıkar. Tersine, $W$ içindeki $\mathbf{x} = (\mathbf{u}, \mathbf{w})$ noktası $\mathbf{F}(\mathbf{x}) = \mathbf{c}$ koşulunu sağlasın. O zaman $\mathbf{G}(\mathbf{x}) = (\mathbf{u}, \mathbf{c})$ noktası $\mathbf{G}(W) = W'$ içindedir, yani $\mathbf{u} \in V$ olur ve $\mathbf{x} = \mathbf{H}(\mathbf{u}, \mathbf{c}) = (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ çıkar.

*Türev.* $V$ içindeki $\mathbf{u}$ için $\mathbf{x} = (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ noktası $W$ içindedir ve $\mathbf{G}$ burada türevlenebilir $\mathbf{H}$ tersine sahiptir. @prop:inverse-derivative-rn gereğince $D\mathbf{G}(\mathbf{x})$ tersinirdir, dolayısıyla $B(\mathbf{x})$ tersinirdir. $\mathbf{F}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$ özdeşliğinin türevini zincir kuralıyla (@thm:chain-rule-rn) alın. $\mathbf{u} \mapsto (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ dönüşümünün Jacobi matrisi $\begin{bmatrix} I \\ D\boldsymbol{\varphi}(\mathbf{u}) \end{bmatrix}$ olduğundan şu eşitlik elde edilir:
$$ A(\mathbf{x}) + B(\mathbf{x}) \, D\boldsymbol{\varphi}(\mathbf{u}) = 0 , $$
Buradan @eq:inv-implicit-jacobian çıkar. $\mathbf{F}$ $C^k$ sınıfındansa $\mathbf{G}$ de öyledir ve @rem:inv-ck gereğince $\mathbf{H}$ ile $\boldsymbol{\varphi}$ da öyledir.
:::

Uygulamada $\boldsymbol{\varphi}$'yi hesaplamazsınız. Onun $\mathbf{b}$ noktasındaki Jacobi matrisini @eq:inv-implicit-jacobian ile hesaplarsınız. Aynı sonuca, denklemlerin türevini alıp türevler için bir doğrusal sistem çözerek de ulaşırsınız.

Teorem son $m$ değişkeni çözer. Herhangi $m$ değişken de aynı işi görür, yeter ki $D\mathbf{F}(\mathbf{a})$ matrisinin bu değişkenlere karşılık gelen $m$ sütunu tersinir bir matris oluştursun: değişkenleri, bunlar en sona gelecek biçimde yeniden numaralandırın. $D\mathbf{F}(\mathbf{a})$ matrisinin rankı $m$ ise matrisin $m$ tane doğrusal bağımsız sütunu vardır ve teorem bunlara karşılık gelen değişkenlere uygulanır. Hangi $m$ değişkeni seçebileceğiniz noktaya bağlıdır.

## Örnekler

::: example ex:inv-sphere-plane (Uzayda bir çember)
$x^2 + y^2 + z^2 = 6$ küresi ile $x + y + z = 4$ düzlemi bir çemberde kesişir ve bu çember $\mathbf{a} = (1, 2, 1)$ noktasını içerir. Burada $n = 3$ ve $m = 2$ olur:
$$ \mathbf{F}(x, y, z) = \begin{bmatrix} x^2 + y^2 + z^2 - 6 \\ x + y + z - 4 \end{bmatrix}, \qquad D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} 2 & 4 & 2 \\ 1 & 1 & 1 \end{bmatrix} . $$
$(y, z)$'yi $x$ cinsinden çözmek için $\mathbf{u} = x$ ve $\mathbf{w} = (y, z)$ alın:
$$ A = \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \qquad B = \begin{bmatrix} 4 & 2 \\ 1 & 1 \end{bmatrix}, \qquad \det B = 2 . $$
Teoreme göre $\mathbf{a}$'nın yakınında çember, $C^1$ sınıfından bir $x \mapsto (\varphi_1(x), \varphi_2(x))$ dönüşümünün grafiğidir ve
$$ \begin{bmatrix} \varphi_1'(1) \\ \varphi_2'(1) \end{bmatrix} = -B^{-1}A = -\frac12 \begin{bmatrix} 1 & -2 \\ -1 & 4 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ -1 \end{bmatrix} . $$
Yani $\mathbf{a}$ noktasında $y' = 0$ ve $z' = -1$ olur ve çemberin orada teğet yönü $(1, 0, -1)$'dir. $x = 1.1$ için doğrusal yaklaşım $(y, z) \approx (2, 0.9)$ verir. Tam değerler $(1.9908, 0.9092)$'dir.

$(x, z)$'yi $y$ cinsinden çözebilir miyiz? $x$ ve $z$ sütunları $\begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$ matrisini oluşturur ve bu matris tekildir, bu yüzden teorem uygulanmaz. Gerçekten de $\mathbf{a}$'nın yakınında $y$ bir parametre olarak kullanılamaz: $y = 2$ değeri, çember üzerindeki en büyük $y$ değeridir. Bu yüzden $2$'nin biraz altındaki bir $y$ için çemberin $\mathbf{a}$ yakınında iki noktası vardır, $y > 2$ için ise hiç yoktur. $x$ ve $y$ sütunları determinantı $-2$ olan $\begin{bmatrix} 2 & 4 \\ 1 & 1 \end{bmatrix}$ matrisini oluşturur, bu yüzden $\mathbf{a}$'nın yakınında $(x, y)$'yi $z$ cinsinden de çözebilirsiniz.
:::

::: example ex:inv-which-variables (Uygun değişkenler için çözmek)
Şu sistem
$$ x^2 - y^2 + uv = 1, \qquad 2xy + u - v = 0 $$
$(x, y, u, v) = (1, 0, 0, 0)$ noktasında sağlanır. Sol tarafların, değişkenler $(x, y, u, v)$ sırasında alındığında, Jacobi matrisi şudur:
$$ \begin{bmatrix} 2x & -2y & v & u \\ 2y & 2x & 1 & -1 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 1 & -1 \end{bmatrix} \quad \text{şu noktada: } (1, 0, 0, 0) . $$
$(x, y)$ sütunları tersinir $2I$ matrisini oluşturur, bu yüzden bu noktanın yakınında sistem $x$ ve $y$'yi $(u, v)$'nin $C^1$ fonksiyonları olarak tanımlar. $A = \begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}$ ve $B = 2I$ ile
$$ D\boldsymbol{\varphi}(0, 0) = -\tfrac12 \begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}, \qquad \text{yani} \qquad \frac{\partial x}{\partial u} = \frac{\partial x}{\partial v} = 0, \quad \frac{\partial y}{\partial u} = -\frac12, \quad \frac{\partial y}{\partial v} = \frac12 . $$
$(u, v)$ sütunları $\begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}$ matrisini oluşturur ve bu matris tekildir. Yani teorem, bu noktada $u$ ve $v$'yi $x$ ile $y$ cinsinden çözmenize izin vermez. $(x, u)$ sütunları $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$ matrisini oluşturur, bu yüzden $x$ ve $u$'yu $y$ ile $v$ cinsinden çözebilirsiniz.
:::

::: check chk:inv-implicit
1. $xyz + \sin(x + y + z) = 0$ denklemi orijinde sağlanır. Orijinin yakınında denklemin $z$'yi $(x, y)$'nin $C^1$ fonksiyonu olarak tanımladığını gösterin ve orijinde $\partial z/\partial x$ ile $\partial z/\partial y$ değerlerini bulun.
2. $5$ bilinmeyenli $3$ denklemden oluşan bir sistemin Jacobi matrisi, bir $\mathbf{a}$ çözümünde rankı $3$ olan bir matristir. $\mathbf{a}$'nın yakınında bilinmeyenlerin kaç tanesini serbestçe seçebilirsiniz ve o zaman kaç tanesi bunların fonksiyonları olur?
:::
