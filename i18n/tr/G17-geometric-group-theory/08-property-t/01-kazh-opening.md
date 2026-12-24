---
title: Hemen hemen değişmez, ama değişmez değil
source: content/G17-geometric-group-theory/08-property-t/01-kazh-opening.md
source_hash: "cfb84de4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$, $\ell^2(\mathbb{Z})$ Hilbert uzayı üzerinde ötelemelerle etki etsin: $k$, $f$'yi $(\pi(k)f)(x) = f(x - k)$ ile verilen $\pi(k)f$ fonksiyonuna gönderir. Her ötelemenin sabit bıraktığı bir fonksiyon sabittir. $\sum |f(x)|^2 < \infty$ koşulunu sağlayan sabit bir fonksiyon $0$'dır. Demek ki $0$ dışında hiçbir fonksiyon değişmez değildir.

Ama hemen hemen değişmez olan fonksiyonlar vardır. $n \geq 1$ için $f_n$, $0, 1, \dots, n - 1$ noktalarında $\frac{1}{\sqrt n}$ değerini, başka her yerde $0$ değerini alsın. O zaman $\|f_n\| = 1$ olur. $0 \leq k \leq n$ için $f_n$ ve $\pi(k)f_n$ fonksiyonları $2k$ noktada farklıdır (@fig:kazh-opening), dolayısıyla şu eşitlik geçerlidir:
$$ \| \pi(k)f_n - f_n \|^2 = \frac{2k}{n} . $$ {#eq:kazh-shift}
Ötelemelerin her sonlu kümesi ve her $\varepsilon > 0$ için öyle bir $n$ buluruz ki bu ötelemelerin hepsi $f_n$'yi $\varepsilon$'dan az hareket ettirir.

Sonlu bir grup farklı davranır. $G$'nin $m$ elemanı olsun ve her $g \in G$'nin, uzunluğu $1$ olan bir $v$ vektörünü $1$'den az hareket ettirdiğini varsayalım. $\bar v = \frac1m \sum_g \pi(g)v$ ortalaması grup tarafından sabit bırakılır. $v$'ye uzaklığı $1$'den küçüktür, dolayısıyla $0$ değildir. Burada hemen hemen değişmez bir vektörün yakınında değişmez bir vektör vardır.

Hangi sonsuz gruplar için hemen hemen değişmez bir vektörün her zaman böyle bir nedeni vardır? Soru, grubun Hilbert uzayları üzerindeki bütün etkileriyle aynı anda ilgilidir. Bu yüzden sonsuz bir grubun bu özelliği taşıyabileceği açık değildir. Kazhdan bu özelliği 1967'de tanımladı [@kazhdan1967].

Önce özelliğin neleri gerektirdiğini çıkarırız: böyle bir grup sonlu üreteçlidir ve bir Hilbert uzayı ya da bir ağaç üzerinde her etki edişinde bir noktayı sabit bırakır. Sonra özelliği üç yolla ispatlarız. Birincisi sonlu bir çizgenin özdeğerlerini, ikincisi bir simit üzerindeki ölçülerin hareketini kullanır. Üçüncüsü, grup halkasında bir bilgisayarın bulabileceği bir denklemi kullanır.

::: check chk:kazh-opening
1. Hangi $n$ değerleri için $1$, $2$ ve $3$ ile ötelemelerin her biri $f_n$'yi $\frac{1}{10}$'den az hareket ettirir?
2. $\mathbb{Z}$, $\mathbb{C}$ üzerinde, $1$ elemanı $i$ ile çarpma olarak etki edecek şekilde etki etsin. $1$, bir $v$ sayısını ne kadar uzağa hareket ettirir? $\mathbb{Z}$'nin hangi elemanları onu sabit bırakır?
3. Sonlu bir grup için verilen akıl yürütmede grubun sonlu olduğunu nerede kullanıyoruz?
:::
