---
title: −1 boyutu ve 1/2 boyutu
source: content/F14-monoidal-categories/12-deligne-theorem/01-dlgn-opening.md
source_hash: "c1f3bee7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boyutu $d$ olan bir vektör uzayının simetrik karesinin boyutu $\frac{1}{2} d(d + 1)$, dış karesinin boyutu $\frac{1}{2} d(d - 1)$'dir. Bu formüller $d = -1$ için ne der? $0$ ve $1$ derler. Böyle davranan bir nesne var mıdır?

Vardır ve Bölüm 11'dedir. $K$, karakteristiği 0 olan bir cisim, $L$ de $\mathsf{sVect}_K$'nin paritesi tek olan doğrusu olsun (@ex:tnag-super-line). Paritesi çift olan $p$ ve paritesi tek olan $q$ taban vektörü bulunan bir süper uzayın [[categorical-dimension|boyutu]] $p - q$'dur (@eq:rgpv-super), dolayısıyla $\dim L = -1$ olur. $L \otimes L$'nin simetrisi $-1$'dir. Demek ki $L$'nin simetrik karesi, yani simetrinin $1$ olduğu parça $0$'dır. Dış kare, $L \otimes L$'nin tümüdür ve bu, derecesi çift olan bir doğrudur. Boyutu $1$'dir.

Demek ki simetrik ve dış kuvvetlerin formülleri $d = -1$ için de geçerlidir. Boyut, taban vektörlerini saymaz. Simetrik grupların nasıl etki ettiğini bilen bir skalerdir.

## Yarım noktanın bir permütasyon temsili

Şimdi $d = \frac{1}{2}$ alın. Hiçbir süper uzayın bu boyutu yoktur. Böyle bir nesnesi olan herhangi bir simetrik kategori var mıdır?

$S_n$, $X = K^n$ üzerinde $v_1, \dots, v_n$ tabanını permüte ederek etki etsin. Şu temsil dönüşümleri vardır:
$$ u \colon K \to X , \quad 1 \mapsto \sum_i v_i , \qquad c \colon X \to K , \quad v_i \mapsto 1 , \qquad m \colon X \otimes X \to X , \quad v_i \otimes v_j \mapsto \delta_{ij} v_i . $$
Bunları bileştirir ve $n$ sayısını ararız. $c \circ u$ bileşkesi $n$'dir. $m^* \colon X \to X \otimes X$, $v_i \mapsto v_i \otimes v_i$ dönüşümü olsun. O zaman $m \circ m^* = 1$ ve $c \circ m \circ m^* \circ u = n$ olur. Demek ki $n$, kurallara yalnızca kapalı bir parçanın değeri olarak girer. Bütün öbür katsayılar 0 ve 1'dir. Bu kurallarda $n$ yerine bir $t \in K$ skaleri yazabiliriz ve hiçbir şey $t$'yi bir doğal sayı olmaya zorlamaz.

Deligne bu gözlemden kategoriler kurdu. Her $t \in K$ için, boyutu $t$ olan bir $X$ nesnesi bulunan böyle bir kategori vardır. Bu kategoriler @sec:dlgn-partitions kısmının konusudur. $t = \frac{1}{2}$ için $X$'in dış kuvvetlerinin boyutları şunlardır:
$$ t = \tfrac{1}{2} , \qquad \tfrac{1}{2} t(t - 1) = -\tfrac{1}{8} , \qquad \tfrac{1}{6} t(t - 1)(t - 2) = \tfrac{1}{16} , \qquad \dots $$ {#eq:dlgn-half-powers}
Bunların hiçbiri $0$ değildir, çünkü her $k$ tam sayısı için $t - k \neq 0$'dır. Paritesi tek olan doğru için hiçbir dış kuvvet sıfır olmaz, ama simetrik kare sıfırdır. $t = \frac{1}{2}$ için hiçbir simetrik kuvvet de sıfır olmaz.

## Bölümün sorusu

@thm:tnag-exterior gereğince, karakteristik 0'daki bir kategori, her nesnenin bir dış kuvveti $0$ ise bir grubun temsillerine yakındır. Paritesi tek olan doğru bu testi geçemez, yine de onun kategorisini betimlemek kolaydır. $t = \frac{1}{2}$ olan nesne de testi geçemez ve onun süper uzaylara giden hiçbir funktörü olmadığını göreceğiz. Bu ikisini ayıran nedir?

Dış ve simetrik kuvvetler, bir inşalar ailesinin, Schur funktörlerinin en basit iki durumudur. Her Young diyagramı için bir tane vardır. Deligne'in cevabı şudur: kategori ancak ve ancak her nesne için en az bir Schur funktörü $0$ veriyorsa bir süper gruptan gelir.

Bu bölümde $K$ bir cisimdir. Bir nesnenin boyutu için $t = \dim X$, önce $w$ ve sonra $v$ olan $vw$ çarpımıyla simetrik grup için $S_n$ yazarız.

::: check chk:dlgn-opening
1. Bir nesnenin boyutu $-2$'dir. Simetrik karesinin ve dış karesinin boyutları nedir? Bu sayıları olan bir süper uzay söyleyin.
2. $K^3$'ün $k$. dış kuvveti hangi $k$'ler için $0$'dır? $t = 3$ ise hangi $k$'ler için $\frac{1}{k!} t(t - 1) \cdots (t - k + 1) = 0$ olur?
3. $(1_X \otimes c) \circ m^*$ ve $m \circ (u \otimes 1_X)$'i hesaplayın.
:::
