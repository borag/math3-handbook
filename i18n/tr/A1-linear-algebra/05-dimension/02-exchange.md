---
title: Değişim lemması
source: content/A1-linear-algebra/05-dimension/02-exchange.md
source_hash: "c68c4ca4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal bağımsız bir liste ile geren bir liste zıt yönlere çeker. Doğrusal bağımsız bir liste çok uzun olamaz, çünkü $\mathbb{R}^m$ içindeki $m$'den fazla vektör doğrusal bağımlıdır. Geren bir liste çok kısa olamaz, çünkü bir vektör yalnızca bir doğruyu gerer. Değişim lemması, her vektör uzayında doğrusal bağımsız listelerin geren listelerden hiçbir zaman daha uzun olmadığını söyler.

::: theorem thm:exchange (Değişim lemması)
$\mathbf{u}_1, \dots, \mathbf{u}_m$ vektörleri doğrusal bağımsız olsun ve $\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_n)$ içinde yer alsın. O zaman $m \le n$.
:::

::: proof
Her $\mathbf{u}_j$, $\mathbf{w}_i$ vektörlerinin bir bileşimidir. Şöyle yazın:
$$ \mathbf{u}_j = a_{1j}\mathbf{w}_1 + a_{2j}\mathbf{w}_2 + \dots + a_{nj}\mathbf{w}_n \qquad (j = 1, \dots, m), $$
ve $A$, elemanları $a_{ij}$ olan $n \times m$ matrisi olsun. $m > n$ olduğunu varsayalım. O zaman $A$'nın satırlarından fazla sütunu vardır ve @cor:more-unknowns gereğince $\mathbb{R}^m$ içinde $A\mathbf{c} = \mathbf{0}$ olan sıfırdan farklı bir $\mathbf{c}$ vardır. Bu $\mathbf{c}$ için
$$ c_1\mathbf{u}_1 + \dots + c_m\mathbf{u}_m = \sum_{j=1}^{m} c_j \sum_{i=1}^{n} a_{ij}\mathbf{w}_i = \sum_{i=1}^{n} \Bigl( \sum_{j=1}^{m} a_{ij}c_j \Bigr) \mathbf{w}_i = \sum_{i=1}^{n} (A\mathbf{c})_i \, \mathbf{w}_i = \mathbf{0} . $$
Bu, $\mathbf{u}_j$ vektörleri arasında, $c_j$ ağırlıklarının en az biri 0'dan farklı olan bir bağımlılıktır. Bu, onların doğrusal bağımsızlığıyla çelişir, bu yüzden $m \le n$.
:::

İspat, $\mathbf{w}_i$ vektörlerinin doğrusal bağımsız olmasını istemez ve uzayın $\mathbb{R}^n$ olmasını da istemez. Soruyu, her $\mathbf{w}_i$ için bir tane olmak üzere $n$ denklemli ve her $\mathbf{u}_j$ için bir tane olmak üzere $m$ bilinmeyenli bir homojen sisteme çevirir. $\mathbf{w}_i$ vektörleri doğrusal bağımlı olduğunda $A$ matrisi tek olmayabilir, ama $A$ için yapılan her seçim işe yarar.

::: example ex:exchange-uses (Lemmanın üç kullanımı)
1. $\mathbb{R}^n$ içindeki herhangi $n + 1$ vektör doğrusal bağımlıdır, çünkü $\mathbf{e}_1, \dots, \mathbf{e}_n$ vektörleri $\mathbb{R}^n$'yi gerer. Bu yine @cor:more-unknowns sonucudur.
2. $1, x, \dots, x^n$ polinomları $\mathcal{P}_n$'yi gerer. Bu yüzden derecesi en çok $n$ olan herhangi $n + 2$ polinom doğrusal bağımlıdır. Örneğin $1 + x$, $x - x^2$, $x^2$ ve $5$ polinomları $\mathcal{P}_2$ içinde doğrusal bağımlıdır ve bunu hiç hesap yapmadan biliriz.
3. $n$ vektörlük hiçbir liste $\mathcal{P}$'yi germez. $1, x, \dots, x^n$ biçimindeki $n + 1$ tek terimli doğrusal bağımsızdır (@ex:independent-polynomials), bu yüzden $n$ vektörün gerdiği uzayın içinde yer alamazlar.
:::

## Steinitz değişimi

Lemma adını, Ernst Steinitz'in 1913'te yayımladığı daha eski bir ispattan alır [@steinitz1913]. Bu ispat $\mathbf{u}_j$ vektörlerini geren listeye birer birer taşır ve her adımda bir $\mathbf{w}_i$ vektörünü dışarı çıkarır. Böylece liste uzunluğunu korur ve yine gerer. Adım tek bir olguya dayanır.

$\mathbf{w}_1, \dots, \mathbf{w}_n$ vektörleri bir $W$ uzayını gersin ve $\mathbf{u} = b_1\mathbf{w}_1 + \dots + b_n\mathbf{w}_n$ için $b_k \neq 0$ olsun. $\mathbf{w}_k$ yerine $\mathbf{u}$ koyun. Yeni liste yine $W$'yi gerer, çünkü
$$ \mathbf{w}_k = \frac{1}{b_k}\Bigl( \mathbf{u} - \sum_{i \neq k} b_i\mathbf{w}_i \Bigr) $$
vektörü yeni listenin germesi içindedir ve bu yüzden @eq:span-extra gereğince germe değişmez. @fig:exchange-step, $\mathbb{R}^3$ içinde bir adımı çiziyor.

::: figure fig:exchange-step {fig=a1-exchange-step width=0.9}
Bir değişim adımı. (a) $\mathbf{w}_1$ ve $\mathbf{w}_2$ vektörleri bir $W$ düzlemini gerer ve $\mathbf{u} = \mathbf{w}_1 + \mathbf{w}_2$ bu düzlemde yer alır. (b) $\mathbf{w}_1$'in ağırlığı 0 değildir, bu yüzden $\mathbf{u}$, $\mathbf{w}_1$'in yerini alır ve $\mathbf{u}$, $\mathbf{w}_2$ aynı düzlemi gerer.
:::

Şimdi $W$ içinde doğrusal bağımsız $\mathbf{u}_1, \dots, \mathbf{u}_m$ vektörlerini alın. $\mathbf{u}_1$'i $\mathbf{w}_i$ vektörlerinin bir bileşimi olarak yazın. $\mathbf{u}_1 \neq \mathbf{0}$ olduğu için ağırlıkların en az biri 0'dan farklıdır, bu yüzden bir $\mathbf{w}_i$ çıkabilir ve $\mathbf{u}_1$ girer. $j$ adımdan sonra liste, $\mathbf{u}_1, \dots, \mathbf{u}_j$ ile $\mathbf{w}_i$ vektörlerinden $n - j$ tanesidir ve $W$'yi gerer. $\mathbf{u}_{j+1}$'i bu listenin bir bileşimi olarak yazın. Kalan $\mathbf{w}_i$ vektörlerindeki ağırlıkların hepsi 0 olsaydı, $\mathbf{u}_{j+1}$ vektörü $\mathbf{u}_1, \dots, \mathbf{u}_j$ vektörlerinin bir bileşimi olurdu ve @prop:independence-criterion buna izin vermez. Yani ağırlığı sıfırdan farklı bir $\mathbf{w}_i$ kalmıştır ve o, $\mathbf{u}_{j+1}$ için yer açar. Her adım için çıkacak bir $\mathbf{w}_i$ gerekir, bu yüzden adımlar $\mathbf{w}_i$ sayısını aşamaz ve $m \le n$ olur.

Steinitz'in ispatı sayımdan fazlasını verir: son adımdan sonra $\mathbf{u}_j$ vektörleri ile $\mathbf{w}_i$ vektörlerinden $n - m$ tanesi birlikte $W$'yi gerer. @sec:bases bir listeyi tabana tamamlamak için lemmanın bu biçimini kullanır. İlk ispat daha kısadır, çünkü @cor:more-unknowns işi Bölüm 2'de yapmıştır.

::: example ex:exchange-run ($\mathbb{R}^3$ içinde değişim)
$\mathbf{w}_1, \mathbf{w}_2, \mathbf{w}_3 = \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ olsun ve $\mathbf{u}_1 = (1, 1, 0)$, $\mathbf{u}_2 = (0, 1, 1)$ alın. Önce $\mathbf{u}_1 = \mathbf{e}_1 + \mathbf{e}_2$ olduğundan $\mathbf{u}_1$, $\mathbf{e}_1$'in yerini alır ve $\mathbf{u}_1, \mathbf{e}_2, \mathbf{e}_3$ vektörleri $\mathbb{R}^3$'ü gerer. Sonra $\mathbf{u}_2 = 0\mathbf{u}_1 + \mathbf{e}_2 + \mathbf{e}_3$ olur. $\mathbf{e}_2$'nin ağırlığı 0 değildir, bu yüzden $\mathbf{u}_2$, $\mathbf{e}_2$'nin yerini alır. $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_3$ listesi $\mathbb{R}^3$'ü gerer ve verilen iki vektörü ile bir standart vektörü içerir.
:::

Bu kitabın Lean kütüphanesi @thm:exchange teoremini, doğrusal bağımsız bir listenin uzunluğunu geren bir kümenin büyüklüğüyle karşılaştıran Mathlib üzerinden ispatlar. Buradaki ifade, `Fin m` ve `Fin n` ile indekslenen listeler için metindeki ifadedir.

::: lean thm:exchange
:::

::: check chk:exchange
1. $\mathbb{R}^3$ içindeki dört vektör doğrusal bağımsız olabilir mi? İki vektör $\mathbb{R}^3$'ü gerebilir mi?
2. $\mathbf{u}_1, \mathbf{u}_2, \mathbf{u}_3$ vektörleri $\mathbf{w}_1, \mathbf{w}_2$ vektörlerinin germesi içinde yer alıyor. Değişim lemması onlar hakkında ne söyler?
3. @ex:exchange-run içinde $\mathbf{u}_2$, $\mathbf{e}_2$ yerine $\mathbf{e}_3$'ün yerini alabilir miydi? $\mathbf{u}_1$'in yerini alabilir miydi?
:::
