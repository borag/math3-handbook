---
title: Teoremin söylemediği
source: content/F14-monoidal-categories/02-coherence/06-mlch-limits.md
source_hash: "c30af309"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

“Bir monoidal kategoride birleştiricilerden oluşan bütün diyagramlar değişmelidir.” İnsanlar bunu söyler ve bu yanlıştır. @prop:mnct-z2 içindeki işaretle $\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$ kategorisini alın ve onu iskeletsel yaptığımızı, yani izomorf nesnelerin eşit olduğunu varsayın. $T$, $K_1$ nesnesi olsun. O zaman $(T \otimes T) \otimes T$ ve $T \otimes (T \otimes T)$ nesnelerinin her ikisi de $T$ nesnesidir. $\alpha_{T, T, T}$ birleştiricisi bir $T \to T$ dönüşümüdür, $1_T$ de öyledir. $x \otimes y \mapsto xy$ ile $K_1 \otimes K_1$'i $K_0$ ile, $K_0 \otimes K_1$ ve $K_1 \otimes K_0$'ı da $K_1$ ile özdeşleştirirsek $\alpha_{T, T, T}$, $-1$ ile çarpmadır. Demek ki $K$ içinde $1 \neq -1$ ise bu iki ok farklıdır.

Bu, tutarlılık teoremiyle çelişmez. $(t \otimes t) \otimes t$ ve $t \otimes (t \otimes t)$ sözcükleri rastlantı sonucu aynı değere sahiptir ve oklar, aynı sözcükler arasındaki iki formel morfizmanın değerleri değildir. Bir diyagram teoremin dışına başka bir yolla da çıkabilir: içinde $\alpha$, $\lambda$ ve $\rho$'dan kurulmamış bir dönüşüm vardır.

::: example ex:mlch-not-formal (Formel olmayan bir diyagram)
$V$, boyutu en az $2$ olan bir $K$-uzayı olsun. $\sigma \colon V \otimes V \to V \otimes V$, $x \otimes y \mapsto y \otimes x$ değiş tokuş dönüşümü, bir formülle verilen bir izomorfizmadır. Yine de $\sigma \neq 1$'dir, çünkü $\sigma(e_1 \otimes e_2) = e_2 \otimes e_1$. Yalnız bir $a \otimes a \to a \otimes a$ formel morfizması vardır, o da birim morfizmadır; bu yüzden $\sigma$ formel değildir. $\sigma$ iki harfin yerini değiştirir, formel morfizmalar ise sırayı korur. Değiş tokuş dönüşümleri başka aksiyomlar ve başka bir teorem gerektirir, bu da Bölüm 5'in konusudur.
:::

## Katı olmayan bir iskelet

@ex:mlch-matrices içinde sonlu boyutlu uzayların bir iskeleti katıydı. Her zaman bir iskelet seçip üzerindeki tensör çarpımını katı biçimde birleşmeli yapabilir miyiz? İlk karşı örnek sonsuz kümeler hakkındadır. Mac Lane'in kitabı bu örneği John Isbell'in adıyla verir [@maclane1998, Bölüm VII].

$\mathcal{S}$, sonlu ya da sayılabilir olan bütün kümelerin kategorisinin bir iskeleti olsun. Bu iskeletin tek bir sonsuz nesnesi $N$ vardır ve $N = \mathbb{N}$ alabiliriz. $N \times N$ kümesi sayılabilir ve sonsuzdur. Demek ki $\mathcal{S}$ içinde $N$'nin kendisiyle her çarpımı, izdüşümlerin bir seçimiyle birlikte, yine $N$ nesnesidir.

::: proposition prop:mlch-isbell (Isbell'in örneği)
$\mathcal{S}$ içinde çarpımlar seçin: bütün $A$ ve $B$ nesneleri için, $A$'ya ve $B$'ye izdüşümleri olan bir $A \times B$ nesnesi. O zaman $f \times (g \times h) \neq (f \times g) \times h$ olacak şekilde $f, g, h \colon N \to N$ dönüşümleri vardır. Demek ki çarpımların ve birleştiricinin hiçbir seçimi için $(\mathcal{S}, \times)$ bir katı monoidal kategori değildir.
:::

::: proof
Burada $N \times N = N$'dir. $p, q \colon N \to N$ bu çarpımın seçilmiş izdüşümleri olsun. $f, g \colon N \to N$ için $f \times g \colon N \to N$ dönüşümü, $p \circ (f \times g) = f \circ p$ ve $q \circ (f \times g) = g \circ q$ koşullarını sağlayan biricik dönüşümdür. $p$ ve $q$ dönüşümleri örtendir, çünkü her eleman ikilisi $N$'nin bir elemanından gelir.

Bütün $f$, $g$ ve $h$ için $f \times (g \times h) = (f \times g) \times h$ olduğunu varsayalım. $p$ ile bileşke alırız. Sol taraf $f \circ p$, sağ taraf $(f \times g) \circ p$ verir. $p$ örten olduğu için $f = f \times g$ olur. Şimdi $q$ ile bileşke alırız. Sol taraf $(g \times h) \circ q$, sağ taraf $h \circ q$ verir. Demek ki bütün $g$ ve $h$ için $g \times h = h$ olur. İkisi birlikte, bütün $f, g \colon N \to N$ için $f = f \times g = g$ verir. Bu yanlıştır, çünkü farklı $N \to N$ dönüşümleri vardır.

$\alpha$ bir birim morfizma ise doğallığı $f \times (g \times h) = (f \times g) \times h$ denklemidir. Demek ki $\alpha$ hiçbir seçim için birim morfizma olamaz.
:::

::: example ex:mlch-isbell-numbers (İki tarafın farklı olduğu bir yer)
Birebir örten bir fonksiyon seçeriz. Her $k + 1 \ge 1$ sayısı, tek bir $(m, n)$ ikilisi için $2^m (2n + 1)$'e eşittir. $k = 2^m(2n + 1) - 1$ sayısı $(m, n)$ ikilisinin yerine geçsin. Böylece $0$ sayısı $(0, 0)$'ın, $1$ sayısı $(1, 0)$'ın, $2$ sayısı da $(0, 1)$'in yerine geçer. $f(n) = n + 1$ ve $g(n) = 2n$ olsun. $2$ sayısı $(0, 1)$'in yerine geçer ve $f \times g$ bu ikiliyi $(1, 2)$'ye gönderir. $(1, 2)$'nin sayısı $2 \cdot 5 - 1 = 9$'dur. Ama $f(2) = 3$ ve $g(2) = 4$'tür, bu yüzden $f \times g$ ne $f$'dir ne de $g$'dir. @fig:mlch-isbell içindeki sol yarı bu adımı gösterir.

Şimdi $h = 1$ alın ve $2$ sayısına yeniden bakın. $f \times (g \times 1)$ için $f$'yi $0$'a, $g \times 1$'i $1$'e uygularız. $1$ sayısı $(1, 0)$'ın yerine geçer ve $g \times 1$ bunu, sayısı $3$ olan $(2, 0)$'a gönderir. Böylece $(1, 3)$'ü, yani $13$ sayısını elde ederiz. $(f \times g) \times 1$ için $f \times g$'yi, $(0, 0)$'ın yerine geçen $0$'a uygularız. Bu, $(1, 0)$'ı, yani $1$ sayısını verir. İkinci bileşen $1$ olarak kalır. Böylece $(1, 1)$'i, yani $5$ sayısını elde ederiz.
:::

::: figure fig:mlch-isbell {fig=f14-mlch-isbell width=0.95}
$f(n) = n + 1$ ve $g(n) = 2n$ ile Isbell'in örneği. Sol: $m$ sütunundaki ve $n$ satırındaki sayı $(m, n)$ ikilisinin yerine geçer ve $2^m(2n + 1) - 1$'e eşittir. $f \times g$ dönüşümü bir sütun sağa gider ve satırı iki katına çıkarır, bu yüzden $2$'yi $9$'a gönderir. Sağ: $f$, $g$ ve $1$'in iki çarpımı, $2$ sayısında. Biri $13$, öbürü $5$ verir.
:::

## Aynı anda katı ve iskeletsel

İkinci karşı örnek için yalnızca $1$ boyutlu uzaylara ve bir işarete ihtiyacımız var. @thm:mlch-strictification gereğince $\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$ kategorisi katı bir kategoriye denktir. Her kategori gibi, iskeletsel bir kategoriye de denktir (@thm:eqv-skeleton). İkisi birden ise fazladır.

::: proposition prop:mlch-skeletal (Katı ya da iskeletsel)
$K$, karakteristiği $2$'den farklı bir cisim olsun ve $\omega$, $\mathbb{Z}/2$'nin @prop:mnct-z2 içindeki, $\omega(1, 1, 1) = -1$ olan normalleştirilmiş 3-koçevrimi olsun. O zaman $\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$, katı ve iskeletsel olan bir monoidal kategoriye monoidal denk değildir.
:::

::: proof
$(F, \varphi, \varphi_0)$, $\mathcal{C} = \mathsf{Vect}_K(\mathbb{Z}/2, \omega)$ kategorisinden katı ve iskeletsel bir $\mathcal{D}$ kategorisine bir monoidal denklik olsun. @prop:mnct-z2 ile çelişecek biçimde, $\omega$'nın bir eş sınır olduğunu gösteririz.

$m_{a, b} \colon K_a \otimes K_b \to K_{a + b}$, $x \otimes y \mapsto xy$ izomorfizması olsun. $\alpha^\omega$'nın tanımı gereğince, $(K_a \otimes K_b) \otimes K_c \to K_{a + b + c}$ dönüşümleri olarak şu geçerlidir:
$$ m_{a, b + c} \circ (1 \otimes m_{b, c}) \circ \alpha = \omega(a, b, c) \; m_{a + b, c} \circ (m_{a, b} \otimes 1) $$ {#eq:mlch-m-omega}
$D_a = F(K_a)$ diyelim. $\mu_{a, b} = F(m_{a, b}) \circ \varphi_{K_a, K_b}$ izomorfizması $D_a \otimes D_b$'den $D_{a + b}$'ye gider. $\mathcal{D}$ iskeletsel olduğu için $D_a \otimes D_b = D_{a + b}$'dir ve $\mu_{a, b}$, $D_{a + b}$'nin bir otomorfizmasıdır. $F$ funktörü dolu ve sadıktır, $K_{a + b}$'nin endomorfizmaları da skalerlerdir. Demek ki tek bir $\beta(a, b) \in K^\times$ için $\mu_{a, b} = F(\beta(a, b) \cdot 1)$ olur. $F(t \cdot 1)$ için $[t]$ yazarız; bu, herhangi bir $D_a$'nın bir endomorfizmasıdır. O zaman $[s] \circ [t] = [st]$ olur.

*Skalerler çarpımdan geçer.* $D_a \otimes D_b = D_{a + b}$'nin endomorfizmaları olarak $[t] \otimes 1 = [t]$ ve $1 \otimes [t] = [t]$ olduğunu iddia ediyoruz. $\varphi$'nin $t \cdot 1_{K_a}$ için doğallığı şunu verir:
$$ \mu_{a, b} \circ ([t] \otimes 1) = F(m_{a, b} \circ (t \cdot 1)) \circ \varphi_{K_a, K_b} = [t] \circ \mu_{a, b} . $$
$D_{a + b}$'nin bütün endomorfizmaları $[s]$ biçimindedir, bu yüzden birbirleriyle değişmelidirler. $\mu_{a, b}$'yi sadeleştirir ve ilk iddiayı elde ederiz. İkincisi aynı yolla ispatlanır.

*$\beta$ için denklem.* @eq:mlch-m-omega eşitliğine $F$'yi uygular ve $\varphi$ dönüşümleriyle bileşke alırız. @def:mcc-monoidal-functor içindeki ilk denklem, $\mathcal{D}$ içinde $\alpha = 1$ ile, ve $\varphi$'nin $m$ dönüşümleri için doğallığı bunu şuna dönüştürür:
$$ \mu_{a, b + c} \circ (1 \otimes \mu_{b, c}) = [\omega(a, b, c)] \circ \mu_{a + b, c} \circ (\mu_{a, b} \otimes 1) . $$
İddia gereğince bu, $\beta(a, b + c) \, \beta(b, c) = \omega(a, b, c) \, \beta(a + b, c) \, \beta(a, b)$ demektir. Demek ki
$$ \omega(a, b, c) = \frac{\beta(b, c) \, \beta(a, b + c)}{\beta(a + b, c) \, \beta(a, b)} , $$
ve bu, $\beta$'nın eş sınırıdır. @prop:mnct-z2 gereğince, $K$'nin karakteristiği $2$ değilse $\omega$ bir eş sınır değildir.
:::

Karakteristik $2$ iken $-1 = 1$'dir, bu yüzden $\omega$ sabit $1$'dir ve çelişki yoktur. @ex:mlch-graded-strict içindeki katı kategoride $T \otimes T$ ve birim nesne iki farklı nesneydi ve işaret, aralarındaki $\theta$ izomorfizmasındaydı. İskeletsel bir kategoride bunun için yer yoktur.

::: pitfall pit:mlch-strict
“Her monoidal kategori katıdır” önermesi yalnızca denklik farkıyla doğrudur. Monoidal denkliklerin koruduğu bir önermeyi ispatlarken $\mathcal{C}$'nin yerine katı bir kategori koyabilirsiniz. Nesneleri verilmiş olan verilmiş bir kategorinin katı olduğunu varsayamazsınız ve onu aynı anda iskeletsel de yapamazsınız.
:::

::: check chk:mlch-limits
1. @prop:mlch-isbell ispatındaki argüman, sonlu kümelerin bir iskeleti için neden işlemez?
2. @ex:mlch-isbell-numbers içindeki numaralandırmayı kullanın. $(f \times g)(5)$'i bulun.
3. @prop:mlch-skeletal ispatı, $\mathcal{D}$'nin katı olduğunu nerede, iskeletsel olduğunu nerede kullanır?
:::
