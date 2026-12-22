---
title: "Elle küçük gruplar"
source: content/A8-representations-of-finite-groups/01-representations-modules/07-rgal-small.md
source_hash: "e18d9553"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi birkaç küçük grubun $\mathbb{C}$ üzerindeki bütün indirgenemez temsillerini denklik farkıyla bulacağız.

## Değişmeli gruplar

@thm:rgal-abelian-degree-one gereğince $C_n = \langle g \rangle$'nin bir indirgenemez temsili, $g$'nin $\lambda^n = 1$ olan bir $\lambda$ sayısıyla etki ettiği bir doğrudur. Demek ki tek bir $m = 0, \dots, n - 1$ için $\lambda = \zeta^m$ olur ve bu $n$ temsilin hiçbir ikisi denk değildir. $C_2 \times C_2 = \{1, a, b, ab\}$ grubunun $a \mapsto \pm 1$ ve $b \mapsto \pm 1$ ile verilen dört indirgenemez temsili vardır.

## $S_3$ grubu

$V$, $S_3$'ün bir indirgenemez temsili olsun. $\dim V = 1$ ise @prop:rgal-sign-standard gereğince $V$ aşikâr temsil ya da işaret temsilidir. Şimdi $\dim V \ge 2$ olsun ve $s = s_1$ yazalım; o zaman $rs = sr^{-1}$ olur. $v$, $\rho(r)$'nin bir özvektörü olsun: $\rho(r)v = \lambda v$ ve $\lambda^3 = 1$. $w = \rho(s)v$ alalım. O zaman
$$ \rho(r)w = \rho(rs)v = \rho(sr^{-1})v = \lambda^{-1}w, \qquad \rho(s)w = \rho(s^2)v = v. $$
Demek ki $v$ ile $w$'nin gerdiği $U$ uzayı bir alt temsildir ve $V$ indirgenemez olduğundan $U = V$ olur. $\dim V \ge 2$ olduğundan $v$ ve $w$ vektörleri bir tabandır. $\lambda = 1$ ise $r$, $I$ olarak etki eder ve $s$, $v$ ile $w$'nin yerlerini değiştirir; dolayısıyla $v + w$'nin gerdiği doğru bir alt temsildir, bu ise imkânsızdır. Demek ki $\lambda$, $\omega$ ya da $\omega^2$'dir ve şunu buluruz:
$$ r \mapsto \begin{pmatrix} \lambda & 0 \\ 0 & \lambda^{-1} \end{pmatrix}, \qquad s \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
$v$ ile $w$'nin yerlerini değiştirmek $\lambda = \omega$ durumunu $\lambda = \omega^2$ durumuna çevirir; dolayısıyla böyle temsillerden denklik farkıyla tek bir tane vardır. Üçgenin düzlemi, derecesi $2$ olan indirgenemez bir temsildir (@prop:rgal-s3-irreducible), dolayısıyla bu temsildir. Böylece $S_3$'ün tam olarak üç indirgenemez temsili vardır ve dereceleri $1$, $1$ ve $2$'dir.

## $D_4$ grubu

Aynı argüman, $r$'nin mertebesi $4$ ve $srs^{-1} = r^{-1}$ alınarak $D_4$ için de işler. @exr:rgal-linear-d4-q8, $r \mapsto \pm 1$ ve $s \mapsto \pm 1$ ile verilen dört doğrusal karakter bulur. Derecesi en az $2$ olan bir indirgenemez $V$ için, $\rho(r)$'nin özdeğeri $\lambda$, $\lambda^4 = 1$, olan bir $v$ özvektörü ile $w = \rho(s)v$, $V$'yi gerer. $\lambda = \pm 1$ ise $\lambda^{-1} = \lambda$ olur; dolayısıyla $r$, $\lambda$ skaleri olarak etki eder ve $v + w$'nin gerdiği doğru bir alt temsildir. Demek ki $\lambda = \pm i$ olur ve iki seçim de derecesi $2$ olan aynı temsili, @sec:rgal-examples kısmındaki kareyi verir. Kare $\mathbb{C}$ üzerinde indirgenemezdir: değişmez bir doğru, $s = \operatorname{diag}(1, -1)$'in bir özvektör doğrusudur, dolayısıyla $e_1$'in ya da $e_2$'nin gerdiği doğrudur; $r$ ise bu doğruların her birini ötekine götürür. $v = (1, -i)$ vektörü, $r$'nin özdeğeri $i$ olan bir özvektörüdür ve $sv = (1, i)$ olur; dolayısıyla kare, $\lambda = i$ durumudur. Demek ki $D_4$'ün derecesi $1$ olan dört, derecesi $2$ olan bir indirgenemez temsili vardır.

## Liste tam mı?

$S_3$ ve $D_4$ için argüman keyfî bir indirgenemez temsilden başladı, bu yüzden listeler tamdır. Genel olarak daha iyi bir test gerekir. $1^2 + 1^2 + 2^2 = 6 = |S_3|$ ve $4 \cdot 1^2 + 2^2 = 8 = |D_4|$ olduğuna dikkat edin. Bölüm 3, $\mathbb{C}$ üzerinde bunun her zaman böyle olduğunu ve indirgenemez temsillerin sayısının eşlenik sınıflarının sayısı olduğunu ispatlar.

## Tümleyeni olmayan bir doğru

Bölüm 2'nin ispatladığı gibi, $\mathbb{C}$ üzerinde bu grupların her temsili indirgenemez temsillerin direkt toplamıdır. $\mathbb{F}_2$ üzerinde bu, $C_2 = \{1, g\}$ için geçerli değildir.
$$ A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} $$
matrisi için $\mathbb{F}_2$ üzerinde $A^2 = I$ olur, dolayısıyla $g \mapsto A$, $\mathbb{F}_2^2$ üzerinde bir temsildir. $e_1$'in gerdiği doğru bir alt temsildir. Öteki iki doğru, $e_2$'nin ve $e_1 + e_2$'nin gerdiği doğrulardır ve $A$ bunların yerlerini değiştirir (@fig:rgal-triangular). Demek ki $e_1$'in gerdiği doğrunun tümleyeni olan bir alt temsil yoktur ve $\mathbb{F}_2^2$ indirgenemez temsillerin direkt toplamı değildir. Bu, A6, @prop:ssm-f2-c2 önermesindeki $\mathbb{F}_2[C_2]$-modülüdür. Bölüm 2 bunun, karakteristik olan $2$'nin $|C_2|$'yi bölmesi yüzünden olduğunu gösterir.

::: figure fig:rgal-triangular {fig=a8-rgal-triangular width=0.95}
$A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisinin $\mathbb{F}_2^2$'nin dört noktası üzerindeki etkisi. $00$ ve $10$'ı sabit bırakır, $01$ ile $11$'in yerlerini değiştirir. $\{00, 10\}$ doğrusu değişmezdir; öteki iki doğru, $\{00, 01\}$ ve $\{00, 11\}$, yer değiştirir, bu yüzden ikisi de değişmez bir tümleyen değildir.
:::

::: check chk:rgal-small
1. $C_4$'ün $\mathbb{C}$ üzerindeki indirgenemez temsillerini listeleyin ve hangilerinin sadık olduğunu söyleyin.
2. $S_3$'ün yukarıdaki temsilinde $\lambda = \omega$ için $s r$'nin matrisini bulun.
3. $\mathbb{F}_2$ üzerinde $g \mapsto A$ temsilinin alt temsillerini bulun.
:::
