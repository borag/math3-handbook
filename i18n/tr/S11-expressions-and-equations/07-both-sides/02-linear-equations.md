---
title: Birinci dereceden denklemler
source: content/S11-expressions-and-equations/07-both-sides/02-linear-equations.md
source_hash: "0c38bd04"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

@fig:bot-form içindeki $5x - 3 = 2x + 9$ denklemine bakın. Her iki taraf da [[linear-expression|birinci dereceden ifade]]dir: bir sayı çarpı $x$, artı bir sayı. Böylece denklemi dört sayı belirler: $x$'in iki [[coefficient|katsayı]]sı ve iki [[constant-term|sabit terim]].

::: figure fig:bot-form {fig=s11-bot-form width=0.5}
$5x - 3 = 2x + 9$ denklemi $ax + b = cx + d$ biçimindedir. Kutular $a = 5$, $b = -3$, $c = 2$ ve $d = 9$ olan dört sayıyı gösterir.
:::

Bu bölümdeki her denklem bu biçimdedir. Ona bir ad verelim.

::: definition def:bot-linear-equation (Birinci dereceden denklem)
Bilinmeyeni $x$ olan **birinci dereceden denklem**, $a$, $b$, $c$ ve $d$ sayı olmak üzere $ax + b = cx + d$ biçimindeki bir denklemdir. Her iki tarafı sadeleştirdiğinizde bu biçimi alan denklemlere de birinci dereceden denklem denir.
:::

::: lean def:bot-linear-equation
:::

Birçok ders kitabı, sadeleştirdikten sonra $x$'li bir terimin kalmasını, yani $a \ne c$ olmasını da ister. Bu kitapta bu koşul aranmaz.

Birinci dereceden denklemlere “doğrusal denklem” de denir: @sec:tables-and-graphs içinde, birinci dereceden bir denklemin her iki tarafının grafikte birer doğru verdiğini göreceksiniz.

::: example ex:bot-linear (Birinci dereceden denklemler)
Her denklem birinci derecedendir. Dört sayıyı, $a$, $b$, $c$, $d$ yazıyoruz.

- $3x + 4 = x + 10$: $a = 3$, $b = 4$, $c = 1$, $d = 10$.
- $7 - 2x = x + 1$: sol tarafı $-2x + 7$ olarak yazın. O zaman $a = -2$, $b = 7$, $c = 1$, $d = 1$.
- $4x = 20$: $a = 4$, $b = 0$, $c = 0$, $d = 20$. Sağ tarafta $0 \cdot x$ vardır.
- $\frac{x}{2} + 1 = 5$: $a = \frac{1}{2}$, $b = 1$, $c = 0$, $d = 5$.
- $2(x + 3) = x + 8$: parantezi [[expand|açarak]] $2x + 6 = x + 8$ elde edin. O zaman $a = 2$, $b = 6$, $c = 1$, $d = 8$.
:::

Her denklem birinci dereceden değildir. $x^2 = 2x$ denkleminde bilinmeyenin karesi vardır ve bu bölümdeki hiçbir işlem onu ortadan kaldırmaz. @fig:bot-square-table iki tarafını bazı sayılar için gösterir.

::: figure fig:bot-square-table {fig=s11-bot-square-table width=0.7}
$x^2 = 2x$ denkleminin iki tarafı $x = 0$ ve $x = 2$ için aynı değeri alır. Bu denklemin iki çözümü vardır, dolayısıyla birinci dereceden değildir.
:::

::: example ex:bot-not-linear (Birinci dereceden olmayan denklemler)
- $x^2 = 2x$ denkleminde $x^2$ karesi vardır. Çözümleri $0$ ve $2$'dir.
- $\frac{1}{x} = 4$ denkleminde bilinmeyen paydadadır. Çözümü $\frac{1}{4}$'dir ama denklem $ax + b = cx + d$ biçiminde değildir.
- $3x + 4$ ise hiç denklem değildir. “$=$” işareti içermeyen bir ifadedir.
:::

## Tek çözüm

Terazi yöntemi, $a \ne c$ olan, yani iki tarafında $x$'in katsayıları farklı olan her birinci dereceden denklem için işe yarar. Tam olarak bir çözüm verir ve bu çözümü dört sayıyla yazabiliriz.

::: proposition prop:bot-one-solution (Katsayılar farklıysa tek çözüm)
$a$, $b$, $c$, $d$, $a \ne c$ koşulunu sağlayan sayılar olsun. O zaman $ax + b = cx + d$ denkleminin tam olarak bir çözümü vardır: $x = \frac{d - b}{a - c}$ sayısı.
:::

::: proof
Terazi yönteminin işlemlerini harflerle yapalım. Her iki taraftan $cx$ çıkaralım. $ax - cx = (a - c)x$ olduğu için $(a - c)x + b = d$ elde ederiz. Her iki taraftan $b$ çıkaralım: $(a - c)x = d - b$. $a - c$ sayısı sıfır olmadığından her iki tarafı ona bölebiliriz: $x = \frac{d - b}{a - c}$. Her işlem denk bir denklem verir. Böylece ilk denklemle son denklemin çözüm kümeleri aynıdır. Son denklemin tam olarak bir çözümü olduğundan ilk denklemin de tam olarak bir çözümü vardır.
:::

::: lean prop:bot-one-solution
:::

$3x + 4 = x + 10$ için formül $x = \frac{10 - 4}{3 - 1} = \frac{6}{2} = 3$ verir; bu da teraziyle bulunan sonuca uyar. Formülü öğrenmeniz gerekmez. Formül, yöntemin her zaman sona erdiğini ve cevabın bir kesir ya da negatif bir sayı olabileceğini gösterir.

::: example ex:bot-negative (Negatif bir çözüm)
$2x + 9 = 5x + 15$ denklemini çözün.

Adım 1. Her iki taraftan $2x$ çıkarın: $9 = 3x + 15$.

Adım 2. Her iki taraftan 15 çıkarın: $-6 = 3x$.

Adım 3. Her iki tarafı 3'e bölün: $x = -2$.

Adım 4. Kontrol edin: $2 \cdot (-2) + 9 = 5$ ve $5 \cdot (-2) + 15 = 5$.
:::

Bir terazi negatif sayıda bilyeyi gösteremez ama semboller gösterebilir. Bundan sonra sembollere güveniyoruz ve teraziyi “iki tarafta da aynı” kuralının bir resmi olarak kullanıyoruz.

$a = c$ ise ne olur? O zaman bilinmeyenler iki taraftan aynı anda gider ve $5 = 2$ ya da $4 = 4$ gibi bilinmeyen içermeyen bir denklem elde edersiniz. Böyle bir denklemin size ne söylediğini Bölüm 12 gösterir.

::: pitfall pit:bot-linear-look (Ortadan kalkan bir kare)
$x(x + 1) = x^2 + 5$ denklemi birinci dereceden değildir, çünkü iki tarafında da $x^2$ karesi vardır. Vazgeçmeyin. Sol tarafı açın: $x^2 + x = x^2 + 5$. Her iki taraftan $x^2$ çıkarın: $x = 5$. Bu, ilk denkleme denk olan birinci dereceden bir denklemdir, bu yüzden tek çözüm $5$'tir. Kontrol edin: $5 \cdot 6 = 30$ ve $25 + 5 = 30$.
:::

::: check chk:bot-linear
1. $6 - x = 3x + 2$ denkleminin $a$, $b$, $c$, $d$ sayılarını yazın.
2. Şu denklemlerden hangileri birinci derecedendir: $2x + 1 = x$, $x^2 + 1 = 10$, $3(x - 1) = 2x$?
3. @prop:bot-one-solution içindeki formülü $4x + 1 = x + 7$ için kullanın. Sonra cevabınızı kontrol edin.
:::
