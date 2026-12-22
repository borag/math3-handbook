---
title: Modüller
source: content/A4-rings/08-modules/01-modh-modules.md
source_hash: "ca0ed92a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $R$, $1$ elemanlı değişmeli bir halkadır. Tanımların çoğu değişmeli olmayan bir halka için de işler, yalnız $R$'nin hangi yandan etki ettiğine biraz dikkat etmek gerekir. Bölümün sonundaki notlar bu dikkatin nerede gerektiğini söyler.

## Tanım

::: definition def:modh-module (Modül)
$R$ değişmeli bir halka olsun. $(r, m) \mapsto rm$ diye yazılan bir $R \times M \to M$ çarpımı olan bir $(M, +)$ değişmeli grubu, bütün $r, s \in R$ ve $m, n \in M$ için aşağıdaki koşulları sağlıyorsa, bu gruba $R$ üzerinde bir **modül** (module) ya da bir $R$-modül denir:

1. $r(m + n) = rm + rn$;
2. $(r + s)m = rm + sm$;
3. $(rs)m = r(sm)$;
4. $1m = m$.
:::

::: lean def:modh-module
:::

Bunlar, cismin yerine bir halka konmuş bir vektör uzayının aksiyomlarıdır. $R$'nin elemanları *skalerler*dir. İşaret kuralları, vektör uzaylarında olduğu gibi, aksiyomlardan çıkar.

::: proposition prop:modh-signs (İşaret kuralları)
Bir $R$-modül $M$ içinde, bütün $r \in R$ ve $m \in M$ için: $0m = 0$, $r0 = 0$, $(-r)m = -(rm)$ ve $(-1)m = -m$.
:::

::: proof
2\. aksiyomdan $0m = (0 + 0)m = 0m + 0m$ olur ve iki yana $-(0m)$ eklemek $0m = 0$ verir. Aynı biçimde 1. aksiyom $r0 = r0 + r0$ verir, yani $r0 = 0$. Sonra $rm + (-r)m = (r + (-r))m = 0m = 0$ olur, bu yüzden $(-r)m = -(rm)$. $r = 1$ alın ve 4. aksiyomu kullanın: $(-1)m = -m$ bulunur.
:::

::: lean prop:modh-signs
:::

## Örnekler

::: example ex:modh-examples (Her yerde modüller)
1. Bir $F$ cismi üzerinde bir vektör uzayı bir $F$-modüldür ve bir $F$-modül bir vektör uzayıdır. Tanımlar aynıdır.
2. $R$ halkası, $R$'nin çarpımı skalerle çarpım olarak alınırsa bir $R$-modüldür. $R^n$ de öyledir: $R^n$, $(r_1, \dots, r_n)$ sütunlarının kümesidir ve toplam ile skalerle çarpım bileşen bileşen tanımlanır.
3. $R$'nin bir $I$ ideali bir $R$-modüldür: toplamlara göre kapalıdır ve $r \in R$, $a \in I$ için $ra \in I$ olur. $R/I$ bölüm halkası da $r(a + I) = ra + I$ ile bir $R$-modüldür.
4. $\varphi: R \to S$ bir halka homomorfizması ise her $S$-modül $M$, $rm = \varphi(r) m$ ile bir $R$-modüldür. Yani bir $S$-modül, $S$'nin her alt halkası üzerinde de bir modüldür ve $R/I$ üzerinde bir modül, $R$ üzerinde de bir modüldür.
5. Bir $X$ kümesinden $R$'ye giden fonksiyonların kümesi, $(f + g)(x) = f(x) + g(x)$ ve $(rf)(x) = r f(x)$ ile bir $R$-modüldür.
:::

İkinci örnek ailesi değişmeli gruplardır. $A$, $+$ ile yazılan bir değişmeli grup olsun. Bir $n$ tam sayısı ve $a \in A$ için $n > 0$ iken $na = a + \dots + a$ ($n$ terim), $0a = 0$ ve $n < 0$ iken $na = -((-n)a)$ koyun. Bunlar A3'teki $a^n$ kuvvetleridir, toplamsal gösterimle yazılmıştır.

::: proposition prop:modh-abelian-z (Değişmeli gruplar tam sayılar üzerindeki modüllerdir)
Her $A$ değişmeli grubu, yukarıdaki gibi $na$ ile bir $\mathbb{Z}$-modüldür ve $A$'yı bir $\mathbb{Z}$-modül yapan tek $\mathbb{Z} \times A \to A$ çarpımı budur.
:::

::: proof
Dört aksiyom, katlar için geçerli yasalardır: $A$ değişmeli olduğu için $n(a + b) = na + nb$, ayrıca $(n + k)a = na + ka$, $(nk)a = n(ka)$ ve $1a = a$. Teklik için $(n, a) \mapsto n * a$ başka böyle bir çarpım olsun. 4. ve 2. aksiyom $1 * a = a$ ve $(n + 1) * a = n * a + a$ verir, bu yüzden tümevarımla $n \geq 0$ için $n * a = na$ olur. @prop:modh-signs gereğince $(-n) * a = -(n * a) = -(na)$, dolayısıyla her $n$ için $n * a = na$ olur.
:::

::: lean prop:modh-abelian-z
:::

Demek ki bir $\mathbb{Z}$-modül bir değişmeli gruptan başka bir şey değildir. Bu bölümün modüller hakkında ispatladığı her şey değişmeli gruplar için de geçerlidir ve A3, Bölüm 8, Bölüm 9'un $R = \mathbb{Z}$ durumudur.

Üçüncü aile A2, Bölüm 7'den gelir. $T$, bir $F$ cismi üzerindeki $V$ vektör uzayında bir doğrusal operatör olsun. Bir $f \in F[x]$ polinomu için $f \cdot v = f(T) v$ koyun. Bu, $V$'yi $V_T$ diye yazılan bir $F[x]$-modül yapar (@def:rcf-module-of-operator). Aksiyomlar geçerlidir, çünkü $(fg)(T) = f(T) g(T)$ ve $(f + g)(T) = f(T) + g(T)$. Sabitler skaler olarak etki eder ve $x$, $T$ olarak etki eder.

::: example ex:modh-rotation (Modül olarak dönme)
$T$, $\mathbb{R}^2$'nin bir dik açı kadar dönmesi olsun: $T(a, b) = (-b, a)$. $V_T$ içinde $x$ değişkeni $x \cdot v = Tv$ ile etki eder, bu yüzden her $v$ için $x^2 \cdot v = T^2 v = -v$ ve $(x^2 + 1) \cdot v = 0$ olur. Örneğin $(x + 2) \cdot (1, 0) = T(1, 0) + 2(1, 0) = (2, 1)$. @fig:modh-operator içindeki resim, $x$'in birkaç vektör üzerindeki etkisini çiziyor.
:::

::: figure fig:modh-operator {fig=a4-modh-operator width=0.6}
Bir dik açı kadar $T$ dönmesi için, $\mathbb{R}[x]$ üzerinde $V_T$ modülü olarak düzlem. Her ok bir $v$ vektöründen $x \cdot v = Tv$ vektörüne gider. Dört adım her vektörü geri getirir ve $x^2 + 1$ her vektörü $0$'a gönderir.
:::

$V_T$ modülü, $V$ vektör uzayından daha fazla yapıya sahiptir. Sonraki kısımda görüleceği gibi, $V$'nin bir alt uzayı yalnızca $T$ onu kendi içine gönderiyorsa $V_T$'nin bir alt modülüdür. Dönme, $0$'dan geçen hiçbir doğruyu sabit bırakmaz, bu yüzden $V_T$'nin yalnızca $0$ ve $V$ alt modülleri vardır.

## Homomorfizmalar

::: definition def:modh-homomorphism (Modül homomorfizması)
$M$ ve $N$ birer $R$-modül olsun. Bir $\varphi: M \to N$ dönüşümü
$$ \varphi(m + m') = \varphi(m) + \varphi(m') \quad\text{ve}\quad \varphi(rm) = r \varphi(m) $$
koşullarını bütün $m, m' \in M$ ve $r \in R$ için sağlıyorsa $\varphi$ dönüşümüne **modül homomorfizması** (module homomorphism) ya da $R$-doğrusal dönüşüm denir. Birebir örten bir homomorfizma bir *izomorfizma*dır ve $M \cong N$ yazılışı böyle bir izomorfizmanın var olduğunu söyler.
:::

::: lean def:modh-homomorphism
:::

Bir izomorfizmanın tersi, doğrusal dönüşümlerdekiyle aynı kısa ispatla, bir homomorfizmadır. Homomorfizmaların bileşkesi bir homomorfizmadır.

::: example ex:modh-homomorphisms (Üç ailede homomorfizmalar)
1. Bir $F$ cismi üzerinde homomorfizmalar, A1'deki doğrusal dönüşümlerdir.
2. $\mathbb{Z}$ üzerinde bir homomorfizma, değişmeli gruplar arasında bir homomorfizmadır. Her grup homomorfizması $\varphi$ için $\varphi(na) = n\varphi(a)$ olur, çünkü $\varphi$ toplamları ve negatifleri korur. Yani ikinci koşul kendiliğinden sağlanır.
3. $F[x]$ üzerinde bir $L: V_T \to W_S$ homomorfizması, $L(x \cdot v) = x \cdot L(v)$ koşulunu, yani $LT = SL$ koşulunu sağlayan bir doğrusal dönüşümdür. O zaman her $f$ polinomu için $L f(T) = f(S) L$ olur. Dolayısıyla ancak ve ancak bir tersinir $L$ doğrusal dönüşümü için $S = LTL^{-1}$ ise $V_T \cong W_S$ olur. Kare matrisler için bu şunu söyler: ancak ve ancak $A$ ve $B$ benzer ise $V_A \cong V_B$ olur.
4. $r \in R$ için $m \mapsto rm$ dönüşümü bir $M \to M$ homomorfizmasıdır. Burada $R$'nin değişmeli olması gerekir: $r(sm) = (rs)m = (sr)m = s(rm)$.
:::

3\. örnek, A2, Bölüm 7'nin nedenidir. Operatörleri benzerlik farkıyla sınıflandırmak, $V_T$ biçimindeki $F[x]$-modülleri izomorfizma farkıyla sınıflandırmaktır. Bölüm 10 bunu Bölüm 9'un teorisiyle yapar.

::: check chk:modh-modules
1. $\mathbb{Z}$, $\mathbb{Q}$'nun çarpımıyla $\mathbb{Q}$ üzerinde bir modül müdür? $\mathbb{Q}$, $\mathbb{Z}$ üzerinde bir modül müdür?
2. $\mathbb{Z}/6$ halkasını bir $\mathbb{Z}$-modül olarak alın ve $4 \cdot 5$ ile $(-2) \cdot 3$ değerlerini hesaplayın.
3. $\mathbb{R}^2$ üzerinde $T(a, b) = (b, 0)$ olsun. $V_T$ içinde $(x^2 + 3x + 1) \cdot (1, 2)$ değerini hesaplayın.
4. $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto n + 1$ dönüşümü bir homomorfizma mıdır? $n \mapsto 3n$ dönüşümü bir homomorfizma mıdır?
:::
