---
title: "sl2-üçlüleri"
source: content/A9-lie-algebras/02-sl2-representations/05-sltw-triples.md
source_hash: "d5eaa929"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir Lie cebirinde sl_2'nin kopyaları

::: definition def:sltw-triple (sl2-üçlüsü)
$L$, $\mathbb{C}$ üzerinde bir Lie cebiri olsun. $L$'nin elemanlarının, hepsi birden $0$ olmayan ve aşağıdaki eşitlikleri sağlayan bir $(x, t, y)$ üçlüsüne $L$ içinde bir **sl2-üçlüsü** (sl2-triple) denir:
$$ [t, x] = 2x, \qquad [t, y] = -2y, \qquad [x, y] = t . $$ {#eq:sltw-triple}
:::

::: lean def:sltw-triple
:::

Bunlar, $e, h, f$'nin yerinde $x, t, y$ olmak üzere @eq:lalg-sl2-table parantezleridir. Demek ki bir sl2-üçlüsü, $\varphi(e) = x$, $\varphi(h) = t$ ve $\varphi(f) = y$ olan, sıfırdan farklı bir $\varphi : \mathfrak{sl}_2 \to L$ [[lie-algebra-homomorphism|homomorfizması]] ile aynı şeydir. $\varphi$'nin çekirdeği $\mathfrak{sl}_2$'nin, $\mathfrak{sl}_2$'den farklı bir idealidir ve $\mathfrak{sl}_2$ basittir (@thm:lalg-sl2-simple), dolayısıyla $\varphi$ birebirdir. Demek ki $x$, $t$, $y$ doğrusal bağımsızdır ve germeleri $\mathfrak{sl}_2$'ye izomorf bir alt cebirdir.

$V$, $L$ üzerinde bir modül ise $\mathfrak{sl}_2$, $V$ üzerinde $zv = \varphi(z)v$ ile etki eder. Demek ki @prop:sltw-symmetric gereğince $t$'nin, $L$'nin sonlu boyutlu her modülü üzerindeki özdeğerleri tam sayıdır. $\dim L$ sonlu ise bu, $L$ üzerindeki $\operatorname{ad} t$'yi de kapsar.

## sl_3 içinde iki üçlü

::: example ex:sltw-triples-sl3 (Bir indis ikilisindeki üçlü ve esas üçlü)
$i \ne j$ için matris birimleri $\mathfrak{sl}_n$ içinde $(E_{ij}, E_{ii} - E_{jj}, E_{ji})$ üçlüsünü verir. $\mathfrak{sl}_3$'te $i = 1$ ve $j = 2$ için bu şudur:
$$ x = E_{12}, \qquad t = \operatorname{diag}(1, -1, 0), \qquad y = E_{21} . $$ {#eq:sltw-root-triple}

$x' = E_{12} + E_{23}$ matrisi, $x'^2 = E_{13} \ne 0$ ve $x'^3 = 0$ ile nilpotenttir. Şu üçlüye aittir:
$$ x' = E_{12} + E_{23}, \qquad t' = \operatorname{diag}(2, 0, -2), \qquad y' = 2E_{21} + 2E_{32} . $$ {#eq:sltw-principal-triple}
Gerçekten, $[t', E_{12}] = (2 - 0)E_{12}$ ve $[t', E_{23}] = (0 + 2)E_{23}$'tür, dolayısıyla $[t', x'] = 2x'$ olur; aynı biçimde $[t', y'] = -2y'$ olur. Ayrıca $[E_{12}, E_{32}] = 0$ ve $[E_{23}, E_{21}] = 0$ olduğundan $[x', y'] = 2(E_{11} - E_{22}) + 2(E_{22} - E_{33}) = t'$'dür.
:::

İki üçlü $\mathbb{C}^3$ doğal modülü üzerinde farklı biçimlerde etki eder. @eq:sltw-root-triple altında $t$'nin özdeğerleri $1, -1, 0$'dır ve toplam terimleri $\langle \mathbf{e}_1, \mathbf{e}_2 \rangle$ ve $\langle \mathbf{e}_3 \rangle$ olmak üzere $\mathbb{C}^3 = V(1) \oplus V(0)$'dır. @eq:sltw-principal-triple altında $t'$'nün özdeğerleri $2, 0, -2$'dir. $\mathbf{e}_1$ vektörü ağırlığı $2$ olan bir ilkel vektördür, dolayısıyla $V(2)$'nin bir kopyasını üretir ve bu, $\mathbb{C}^3$'ün tümüdür.

::: proposition prop:sltw-sl3-restrictions (İki üçlü altında $\mathfrak{sl}_3$'ün adjoint modülü) {lean="none: a computation with explicit matrices of sl3 and two triples; Mathlib has no such example"}
$\mathfrak{sl}_2$ üzerinde bir modül olarak $\mathfrak{sl}_3(\mathbb{C})$'nin adjoint modülü şunlara izomorftur:

1. @eq:sltw-root-triple üçlüsü altında $V(2) \oplus V(1) \oplus V(1) \oplus V(0)$;
2. @eq:sltw-principal-triple üçlüsü altında $V(4) \oplus V(2)$.
:::

::: proof
Bir $t = \operatorname{diag}(t_1, t_2, t_3)$ köşegen matrisi için $[t, E_{ij}] = (t_i - t_j)E_{ij}$, köşegen $d$ için ise $[t, d] = 0$'dır. Demek ki $\operatorname{ad} t$, $i \ne j$ olan altı $E_{ij}$ biriminden ve izi $0$ olan iki köşegen matristen oluşan taban üzerinde köşegendir. Özdeğerleri altı $t_i - t_j$ farkı ve iki kez $0$'dır.

$t = \operatorname{diag}(1, -1, 0)$ için $E_{12}, E_{13}, E_{32}$ birimlerinin ağırlıkları $2, 1, 1$, $E_{21}, E_{31}, E_{23}$'ün ağırlıkları $-2, -1, -1$'dir. Demek ki $n_2 = 1$, $n_1 = 2$ ve $n_0 = 2$'dir. Kısım 2.7'de bu kısım kullanılmadan ispatlanan @prop:sltw-complete-reducibility gereğince modül, indirgenemez modüllerin bir direkt toplamıdır. @eq:sltw-multiplicity gereğince $a_2 = 1$, $a_1 = 2$ ve $a_0 = 2 - 1 = 1$'dir.

$t' = \operatorname{diag}(2, 0, -2)$ için $E_{12}, E_{23}, E_{13}$ birimlerinin ağırlıkları $2, 2, 4$'tür ve devriklerinin ağırlıkları bunların ters işaretlileridir. Demek ki $n_4 = 1$, $n_2 = 2$ ve $n_0 = 2$'dir ve tek sayı olan ağırlıkların bütün katlılıkları $0$'dır. Bu, $a_4 = 1$, $a_2 = 2 - 1 = 1$ ve $a_0 = 2 - 2 = 0$ verir.
:::

Toplam terimlerini matrislerde görebiliriz (@fig:sltw-sl3-triples). Birinci maddede $V(2)$, üçlünün kendisinin germesidir. $V(1)$'in iki kopyası $\langle E_{13}, E_{23} \rangle$ ve $\langle E_{32}, E_{31} \rangle$, yani son sütun ve son satırdır. $V(0)$ toplam terimini, sol üst köşeyle değişmeli olan $\operatorname{diag}(1, 1, -2)$ gerer. İkinci maddede $V(4)$'ü $E_{13}$ ilkel vektörü üretir ve $V(2)$ üçlünün germesidir. @exr:sltw-sl3 önermeyi bu vektörlerden, Kısım 2.7'yi kullanmadan ispatlar.

::: figure fig:sltw-sl3-triples {fig=a9-sltw-sl3-triples width=0.95}
İki üçlü altında $\mathfrak{sl}_3$'ün, dizilere kesilmiş adjoint modülü. Her nokta bir ağırlık vektörü taşır. (a) altında satırlar $V(2)$, $V(1)$, $V(1)$ ve $V(0)$'dır. (b) altında $V(4)$ ve $V(2)$'dir. $z$ vektörü $\operatorname{diag}(1, 1, -2)$'dir. Her iki durumda da boyut $8$'dir.
:::

## Her nilpotent eleman bir üçlünün içindedir

$V(m)$ üzerindeki $e$ matrisinin, köşegenin hemen üstünde $m, m - 1, \dots, 1$ sıfırdan farklı elemanları, bütün öteki yerlerde $0$ vardır. Demek ki tek bir Jordan bloğu olan nilpotent bir matristir. Bunu tersine çevirebiliriz. $x \ne 0$, $\mathfrak{sl}_n(\mathbb{C})$ içinde nilpotent bir matris olsun. Jordan biçimi (@thm:jor-existence) gereğince $\mathbb{C}^n$, $x$'in her biri üzerinde tek bir bloğu olan, blok büyüklükleri $d_1, \dots, d_r$ olan alt uzayların direkt toplamıdır. Büyüklüğü $d$ olan bir blok, $V(d - 1)$ üzerindeki $e$'ye benzerdir, çünkü ikisi de tek bloklu nilpotent matrislerdir. Demek ki $t$ ve $y$'yi her alt uzay üzerinde, $h$ ve $f$'nin $V(d_i - 1)$ üzerindeki matrisleri olarak seçebiliriz. Bunların izleri $0$'dır ve $(x, t, y)$, $\mathfrak{sl}_n(\mathbb{C})$ içinde bir sl2-üçlüsüdür. @eq:sltw-principal-triple üçlüsü, büyüklüğü $3$ olan tek bir blok durumudur.

Jacobson-Morozov teoremi bunun her yarı basit Lie cebirinde geçerli olduğunu söyler. Onu ispatsız ifade ediyoruz.

$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri (Bölüm 3'teki @def:nsol-semisimple; sonlu boyutlu her basit Lie cebiri böyledir) ve $x \ne 0$, $L$'nin $\operatorname{ad} x$ nilpotent olan bir elemanı olsun. O zaman $(x, t, y)$ bir sl2-üçlüsü olacak biçimde $t, y \in L$ vardır [@jacobson1962, Bölüm III].

::: check chk:sltw-triples
1. $(E_{13}, E_{11} - E_{33}, E_{31})$'in $\mathfrak{sl}_3$ içinde bir sl2-üçlüsü olduğunu kontrol edin.
2. $(2E_{12}, E_{11} - E_{22}, 2E_{21})$ bir sl2-üçlüsü müdür? $E_{21}$'in hangi katı onu düzeltir?
3. $(x, t, y)$, $L$ içinde bir sl2-üçlüsü ve $L$ değişmeli olsun. Bu olanaklı mıdır?
:::
