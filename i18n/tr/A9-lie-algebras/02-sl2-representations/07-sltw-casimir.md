---
title: "Merkezî bir operatör"
source: content/A9-lie-algebras/02-sl2-representations/07-sltw-casimir.md
source_hash: "0e66060b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her şeyle değişmeli olan bir operatör

Bir modül üzerindeki $e$, $h$ ve $f$ operatörleri birbiriyle değişmeli değildir. Derecesi $2$ olan bir bileşim üçüyle de değişmelidir.

::: proposition prop:sltw-c-central ($c$ operatörü merkezîdir) {lean="none: Mathlib has no Casimir element of sl2 in the enveloping algebra"}
$\mathfrak{sl}_2$ üzerindeki her modülde
$$ c = ef + fe + \tfrac12 h^2 $$ {#eq:sltw-c}
operatörü $e$, $h$ ve $f$ ile değişmelidir.
:::

::: proof
Operatörler için $[ab, z] = a[b, z] + [a, z]b$ eşitliğini kullanırız. $[f, e] = -h$ ve $[h, e] = 2e$ ile,
$$ \begin{aligned} [ef, e] &= e[f, e] = -eh, \\ [fe, e] &= [f, e]e = -he, \\ [\tfrac12 h^2, e] &= \tfrac12(h \cdot 2e + 2e \cdot h) = he + eh . \end{aligned} $$
Toplam $0$'dır. $[e, f] = h$ ve $[h, f] = -2f$ ile, aynı biçimde $[ef, f] = hf$, $[fe, f] = fh$ ve $[\tfrac12 h^2, f] = -hf - fh$'dir; toplamları $0$'dır. Son olarak $[ef, h] = e[f, h] + [e, h]f = 2ef - 2ef = 0$'dır. Aynı biçimde $[fe, h] = 0$'dır ve $h^2$, $h$ ile değişmelidir.
:::

$c$'nin $V$ üzerinde bir operatör olduğuna, $\mathfrak{sl}_2$'nin bir elemanı olmadığına dikkat edin. $ef$ çarpımının bir Lie cebirinde anlamı yoktur. Bölüm 10, $c$'nin içinde bulunduğu bir birleşmeli cebir kurar. $ef = fe + h$ ile şunu da yazabiliriz:
$$ c = 2fe + h + \tfrac12 h^2 = 2ef - h + \tfrac12 h^2 . $$ {#eq:sltw-c-two-forms}

Örneğin $V(2)$ üzerinde @ex:sltw-v2-v4, $ef = \operatorname{diag}(2, 2, 0)$, $fe = \operatorname{diag}(0, 2, 2)$ ve $\tfrac12 h^2 = \operatorname{diag}(2, 0, 2)$ verir. Toplam $\operatorname{diag}(4, 4, 4)$, yani bir skalerdir.

::: proposition prop:sltw-c-scalar ($c$'nin skaleri) {lean="none: Mathlib has no Casimir element of sl2, and the scalar needs the module V(m)"}
$V(m)$ üzerinde $c$ operatörü $m(m + 2)/2$ skaleridir.
:::

::: proof
$R$, $V(m)$ üzerindeki operatörlerin $e$, $h$ ve $f$ ile üretilen cebiri olsun. Bir alt uzay ancak ve ancak $R$ için bir alt modül ise $\mathfrak{sl}_2$ için bir alt modüldür, dolayısıyla $V(m)$ bir [[simple-module|basit]] $R$-modülüdür. @prop:sltw-c-central gereğince $c$, $R$ ile değişmelidir. Demek ki [[schur-lemma|Schur lemması]], cebirsel kapalı $\mathbb{C}$ cismi için @prop:ssm-schur-closed biçimiyle, $c$'nin bir skaler olduğunu söyler.

Onu bulmak için $c = 2fe + h + \tfrac12 h^2$'yi $v_0$ ilkel vektörüne uygulayın. $ev_0 = 0$ ve $hv_0 = mv_0$ olduğundan $cv_0 = (m + \tfrac12 m^2)v_0 = \tfrac12 m(m + 2)v_0$'dır.
:::

Değerler $m \ge 0$ ile birlikte artar, çünkü $\tfrac12(m + 1)(m + 3) - \tfrac12 m(m + 2) = m + \tfrac32 > 0$'dır. Demek ki skalerleri aynı olan sonlu boyutlu iki indirgenemez modül izomorftur (@fig:sltw-c-values).

::: figure fig:sltw-c-values {fig=a9-sltw-c-values width=0.85}
$m = 0, \dots, 7$ için $c$'nin $V(m)$ üzerindeki $m(m + 2)/2$ skaleri. $0, \tfrac32, 4, \tfrac{15}{2}, 12, \tfrac{35}{2}, 24, \tfrac{63}{2}$ değerleri artar, dolayısıyla $c$ indirgenemez modülleri birbirinden ayırır.
:::

::: algorithm alg:sltw-c (Bir modül üzerinde c'nin matrisi)
Girdi: bir modül üzerinde $e$, $h$, $f$'nin matrisleri. Çıktı: $c$'nin matrisi.

1. $ef$, $fe$ ve $h^2$ çarpımlarını hesaplayın.
2. $ef + fe + \tfrac12 h^2$'yi döndürün.
:::

```go file=examples/A9/sl2/sl2.go region=central
c := Add(Mul(v.E, v.F), Mul(v.F, v.E))
c = Add(c, Scale(big.NewRat(1, 2), Mul(v.H, v.H)))
```

Testler $V(3)$ üzerinde $\tfrac{15}{2}$, $V(7)$ üzerinde $\tfrac{63}{2}$ bulur. $V(3) \otimes V(2)$ üzerinde büyüklüğü $12$ olan matris bir skaler değildir ve, $V(5) \oplus V(3) \oplus V(1)$ üzerinde olması gerektiği gibi, $(c - \tfrac{35}{2})(c - \tfrac{15}{2})(c - \tfrac32) = 0$ eşitliğini sağlar.

::: example ex:sltw-c-tensor (Bir tensör çarpımını c ile parçalarına ayırmak)
$V(1) \otimes V(1)$ üzerinde $0$'ın, tabanı $x \otimes y$, $y \otimes x$ olan ağırlık uzayına bakın. Burada $h = 0$'dır, dolayısıyla @eq:sltw-c-two-forms gereğince $c = 2fe$'dir. Her iki vektör $e$ altında $x \otimes x$'e gider ve $f(x \otimes x) = x \otimes y + y \otimes x$'tir. Demek ki $c$ her ikisini de $2(x \otimes y + y \otimes x)$'e gönderir. $x \otimes y + y \otimes x$ üzerinde özdeğeri $V(2)$'nin skaleri olan $4$, $x \otimes y - y \otimes x$ üzerinde ise $V(0)$'ın skaleri olan $0$'dır. Demek ki $c$'nin özuzayları iki toplam terimidir.
:::

## Her modül indirgenemez modüllerin direkt toplamıdır

::: proposition prop:sltw-complete-reducibility (Sonlu boyutlu modüller yarı basittir) {lean="none: Mathlib has no complete reducibility for modules of sl2; the proof uses the Casimir element"}
$\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu her modül, indirgenemez modüllerin bir direkt toplamıdır. Demek ki bir [[semisimple-module|yarı basit modüldür]] ve her alt modülün, alt modül olan bir tümleyeni vardır.
:::

::: proof
$V$ sonlu boyutlu bir modül olsun.

*Adım 1: $c$'nin tek bir özdeğeri.* @thm:jor-decomposition gereğince $V$, $c$'nin [[generalized-eigenspace|genelleştirilmiş özuzaylarının]] direkt toplamıdır. Bunların her biri bir $a \in \mathbb{C}$ için $c - a$'nın bir kuvvetinin çekirdeğidir. $c$, $e$, $h$ ve $f$ ile değişmeli olduğundan bu çekirdek bir alt modüldür. Demek ki $c - a$'nın $V$ üzerinde nilpotent olduğunu ve $V \ne 0$ olduğunu varsayabiliriz. $U$, $V$'nin sıfırdan farklı bir bölüm modülü olsun. @prop:sltw-symmetric önermesinin ispatındaki gibi $U$'nun, bölüm modülleri indirgenemez olan bir alt modüller zinciri vardır. Her $V(m)$ bölüm modülü üzerinde $c$, $m(m + 2)/2$ skaleridir ve $c - a$ nilpotenttir, dolayısıyla $m(m + 2)/2 = a$'dır. Farklı $m$'lerin skalerleri farklıdır. Demek ki bütün $U$'lar için böyle bütün zincirlerdeki bütün bölüm modüllerinde aynı $m$ bulunur.

*Adım 2: en büyük ağırlık.* $V$'nin, $r$ tane $V(m)$ bölüm modülü olan bir zinciri olsun. @eq:sltw-count-strings gereğince $V$'nin ağırlıkları, her biri için $n_\lambda = r$ olmak üzere, $m, m - 2, \dots, -m$'dir. $P$, $h$'nin $m$ için genelleştirilmiş özuzayı olsun, dolayısıyla $\dim P = r$'dir. $(h - \lambda - 2)e = e(h - \lambda)$ ve $(h - \lambda + 2)f = f(h - \lambda)$ olduğundan, $e$ ve $f$, $h$'nin genelleştirilmiş özuzaylarını ağırlık uzaylarıyla aynı biçimde taşır. $m + 2$ ve $-m - 2$ sayıları $V$'nin ağırlıkları değildir, dolayısıyla $eP = 0$ ve $f^{m+1}P = 0$'dır.

*Adım 3: $h$, $P$ üzerinde $m$ skaleridir.* Önce, $f^m$, $P$ üzerinde birebirdir. $f^m$'nin $P$ üzerindeki $K$ çekirdeği $h$ altında değişmezdir, çünkü $hf^m = f^m(h - 2m)$'dir. $K \ne 0$ ise $K$, $h$'nin bir $v$ özvektörünü içerir. Özdeğeri $m$'dir ve $ev = 0$'dır, dolayısıyla $v$, ağırlığı $m$ olan bir ilkel vektördür. Ama o zaman @thm:sltw-classification gereğince $f^mv \ne 0$'dır; çelişki. Şimdi herhangi bir $v \in P$ alın. @lem:sltw-commutation gereğince
$$ 0 = e f^{m+1} v = f^{m+1} e v + (m + 1) f^m (h - m) v = (m + 1) f^m(h - m)v . $$
$(h - m)v \in P$ olduğundan ve $f^m$, $P$ üzerinde birebir olduğundan $(h - m)v = 0$'dır.

*Adım 4: yeterince dizi.* Demek ki sıfırdan farklı her $v \in P$, ağırlığı $m$ olan bir ilkel vektördür ve @thm:sltw-classification gereğince indirgenemez bir alt modül üretir. $S$ bu alt modüllerin toplamı olsun. $P \subseteq S$ olduğundan $V/S$'de $m$ ağırlığının katlılığı $r - r = 0$'dır. $V/S \ne 0$ ise, adım 1 gereğince bölüm modülleri $V(m)$ olan bir zinciri vardır ve $m$ ağırlığı onda bulunur; çelişki. Demek ki $V = S$, indirgenemez alt modüllerin bir toplamıdır.

@prop:sltw-c-scalar önermesinin ispatındaki gibi, $\mathfrak{sl}_2$ için alt modüller, $e$, $h$ ve $f$ ile üretilen cebir için alt modüllerdir. Demek ki @thm:ssm-equivalent uygulanır: basit modüllerin bir toplamı basit modüllerin bir direkt toplamıdır ve her alt modülün bir tümleyeni vardır.
:::

Demek ki $\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu her modülde $h$ operatörü köşegenleştirilebilirdir ve $n_\lambda = \dim V_\lambda$'dır. $a_m = \dim V_m - \dim V_{m+2}$ sayıları modülü tümüyle betimler: ağırlıkları ve katlılıkları aynı olan iki modül izomorftur.

::: pitfall
Önerme her Lie cebiri için geçerli değildir. $e$'nin gerdiği doğru değişmeli bir Lie cebiridir ve $\mathbb{C}^2$ onun üzerinde bir modüldür; bu modülde $\mathbb{C}\mathbf{e}_1$, tümleyeni olmayan bir alt modüldür.
:::

Bölüm 5, $\mathbb{C}$ üzerindeki her yarı basit Lie cebiri için $c$ gibi bir operatör, yani Casimir elemanını tanımlar ve orada aynı sonucu ispatlamak için onu kullanır. @exr:sltw-second-proof bu ispatı $\mathfrak{sl}_2$ için yürütür.

::: check chk:sltw-casimir
1. $V(8)$ üzerinde $c$ hangi skalerdir? Üzerinde $c$'nin $5$ olduğu sonlu boyutlu indirgenemez bir modül var mıdır?
2. $c$'nin $V(2) \oplus V(1)$ üzerindeki izini bulun.
3. Son ispatın 3. adımında, karakteristiğin $0$ olması nerede kullanılır?
:::
