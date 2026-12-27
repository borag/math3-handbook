---
title: Schur lemması
source: content/A6-modules/10-semisimple-modules/02-ssm-schur.md
source_hash: "697a3fbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Basit modüller arasındaki dönüşümler

Bir homomorfizmanın çekirdeği ve görüntüsü alt modüllerdir. Kaynak ve hedef basit olduğunda her birinin iki seçeneği vardır ve geriye neredeyse hiçbir şey kalmaz (@fig:ssm-schur).

::: theorem thm:ssm-schur (Schur lemması)
$S$ ve $T$ basit sol $R$-modüller ve $f : S \to T$ bir $R$-doğrusal dönüşüm olsun. O zaman $f = 0$ ya da $f$ bir izomorfizmadır. Yani $S \not\cong T$ ise $\operatorname{Hom}_R(S, T) = 0$ olur ve $\operatorname{End}_R(S)$ bir bölme halkasıdır.
:::

::: proof
$\ker f$ çekirdeği $S$'nin bir alt modülüdür, bu yüzden $0$ ya da $S$'dir. $f(S)$ görüntüsü $T$'nin bir alt modülüdür, bu yüzden $0$ ya da $T$'dir. $\ker f = S$ ise $f = 0$ olur. Aksi hâlde $\ker f = 0$ olur. $S \neq 0$ olduğundan $f(S) \neq 0$ çıkar. O zaman $f(S) = T$ olur ve $f$ birebir ve örtendir.

$S = T$ için, sıfırdan farklı her $f \in \operatorname{End}_R(S)$ birebir ve örtendir ve ters dönüşümü $R$-doğrusaldır. Yani $\operatorname{End}_R(S)$ halkasının sıfırdan farklı her elemanının tersi vardır. $S \neq 0$ olduğundan $S$'nin birim dönüşümü $0$ değildir, bu yüzden halka $0$ değildir. Dolayısıyla bu bir bölme halkasıdır.
:::

::: lean thm:ssm-schur
:::

Bu sonuca **Schur lemması** (Schur's lemma) denir. Bölme halkalarının modül teorisinde ortaya çıkmasının nedeni budur. Bölme halkaları, basit modüllerin endomorfizma halkaları olarak karşımıza çıkar.

::: figure fig:ssm-schur {fig=a6-ssm-schur width=0.85}
Basit modüller arasında bir $f : S \to T$ dönüşümü. Çekirdek $0$ ve $S$ alt modüllerinden biridir, görüntü ise $0$ ve $T$'den biridir. Ya $f$ bütün $S$'yi $0$'a gönderir (solda) ya da birebir ve örtendir (sağda).
:::

::: example ex:ssm-end-column (Sütunların endomorfizmaları)
$D$ bir bölme halkası, $R = M_n(D)$ ve $S = D^n$ olsun. $d \in D$ için $\rho_d(v) = vd$ olsun. $A(vd) = (Av)d$ olduğundan bu dönüşüm $R$-doğrusaldır. Tersine, $f \in \operatorname{End}_R(S)$ ve $f(e_1) = w$ olsun. $E_{11} e_1 = e_1$ olduğundan $w = f(E_{11} e_1) = E_{11} w$ buluruz. Yani bir $d \in D$ için $w = e_1 d$ olur. Her $v$, ilk sütunu $v$ ve diğer sütunları $0$ olan $A$ matrisi için $A e_1$ biçimindedir. Böylece $f(v) = A f(e_1) = A e_1 d = vd$ olur ve $f = \rho_d$ çıkar. Şimdi $\rho_d \rho_{d'}(v) = v d' d$ olduğundan $d \mapsto \rho_d$ çarpımların sırasını tersine çevirir. Yani $\operatorname{End}_R(D^n) \cong D^{\mathrm{op}}$ olur, bu da karşıt halkadır (@def:lmod-opposite-ring).
:::

## Cebirsel kapalı cisim üzerinde endomorfizmalar

$k$ bir cisim olsun. Bir $k$-cebiri $R$, $k$'den $R$'nin merkezine giden bir halka homomorfizması olan bir halkadır. O zaman bir $R$-modül bir $k$-vektör uzayıdır ve her $c \in k$, $R$'nin her elemanıyla değişmeli olduğu için bu uzay üzerinde bir $R$-doğrusal dönüşümle etki eder. Böylece $k$, skaler dönüşümler olarak $\operatorname{End}_R(S)$ içinde yer alır.

::: proposition prop:ssm-schur-closed (Cebirsel kapalı cisim üzerinde Schur lemması)
$k$ cebirsel kapalı bir cisim, $R$ bir $k$-cebiri ve $S$, $\dim_k S$ sonlu olan basit bir $R$-modül olsun. O zaman her $R$-doğrusal $f : S \to S$ dönüşümü bir $c \in k$ için $c \cdot \mathrm{id}$ biçimindedir. Yani $\operatorname{End}_R(S) = k$ olur.
:::

::: proof
$f$ dönüşümü, sonlu boyutlu ve $S \neq 0$ olan uzayda $k$-doğrusaldır. $k$ cebirsel kapalı olduğundan karakteristik polinomunun $k$ içinde bir kökü $c$ vardır. Yani $f - c \cdot \mathrm{id}$ birebir değildir. Bu dönüşüm $R$-doğrusaldır, bu yüzden @thm:ssm-schur gereğince $0$'dır.
:::

::: lean prop:ssm-schur-closed
:::

$k$ üzerindeki koşul gereklidir. $\mathbb{R}$ üzerinde, $x^2 + 1$ indirgenemez olduğundan $S = \mathbb{R}[x]/(x^2 + 1)$ modülü $A = \mathbb{R}[x]$ üzerinde basittir. Onun $A$-doğrusal dönüşümleri, değişmeli $S$ halkasından alınan $a$ için $s \mapsto as$ dönüşümleridir (@thm:lmod-end-of-r, $R = S$ ile, çünkü $A$ modüle $S$ üzerinden etki eder). Yani $\operatorname{End}_A(S) \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ olur. Bu, $\mathbb{R}$'den büyük bir bölme halkasıdır. $1, x$ tabanında $x$'in sınıfı, dik açılı $J$ dönmesi olarak etki eder. $J$ ile değişmeli olan dönüşümler $a I + b J$ biçimindedir ve $M_2(\mathbb{R})$ içindeki $\mathbb{C}$ kopyasını oluşturur.

Aynısı bir grup cebirinde de olur. $C_3 = \langle g \rangle$ devirli grubu, $x$'in sınıfı $u$ olmak üzere $g s = u s$ ile $S = \mathbb{Q}[x]/(x^2 + x + 1)$ üzerinde etki eder. $S$'nin $u$ altında değişmez bir alt uzayı $0$, bir doğru ya da $S$'dir. Bir $\mathbb{Q}s$ doğrusu $s$'yi bir özvektör yapardı, oysa $u$'nun rasyonel özdeğeri yoktur. Yani $S$ basit bir $\mathbb{Q}[C_3]$-modüldür ve $\operatorname{End}(S) \cong S \cong \mathbb{Q}(\omega)$, $\mathbb{Q}$ üzerinde $2$ boyutludur. Burada $\omega = e^{2\pi i/3}$ alınır. $\mathbb{C}$ üzerinde $u$ operatörünün $\omega$ ve $\omega^2$ olmak üzere iki özdeğeri vardır ve $\mathbb{C} \otimes_{\mathbb{Q}} S$ iki doğruya ayrışır. Bunların her birinin endomorfizma halkası $\mathbb{C}$'dir.

Sonlu boyut da gereklidir. Rasyonel fonksiyonların $k(t)$ cismi, her cisim gibi, kendi üzerinde basit bir modüldür. Onun $k(t)$ üzerindeki endomorfizmaları, $k(t)$'nin elemanlarıyla çarpımlardır ve bu, $k$'den büyüktür (@exr:ssm-which-simple).

::: pitfall pit:ssm-schur-converse (Karşıtı doğru değildir)
Endomorfizma halkası bir bölme halkası olan bir modül basit olmak zorunda değildir. $R = T_2(k)$, bir $k$ cismi üzerindeki üst üçgen matrisler ve $M = k^2$ sütun modülü olsun. Bir $R$-doğrusal dönüşüm, $E_{11}$, $E_{12}$ ve $E_{22}$ ile değişmeli olan bir $B$ matrisidir. Birinci koşul $B$'yi köşegen yapar, $B = \operatorname{diag}(a, b)$, ikinci koşul ise $a = b$ verir. Yani $\operatorname{End}_R(M) = k$ olur ve bu bir cisimdir. Ama $k e_1$ bir alt modüldür, bu yüzden $M$ basit değildir.
:::

::: check chk:ssm-schur
1. $p \neq q$ asalları için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/p, \mathbb{Z}/q)$ kümesini ve $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/p)$ halkasını bulun.
2. $\operatorname{End}_{\mathbb{Q}[x]}(\mathbb{Q}[x]/(x^2 - 2))$ halkasını bulun.
3. $S$ basit bir $\mathbb{C}[x]$-modül olsun. $x$ neden $S$ üzerinde bir skaler olarak etki eder?
:::
