---
title: Alıştırmalar
source: content/F9-forcing/01-models-absoluteness/exercises.md
source_hash: "f87c192f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:absm-union {level=1}
1. $\bigcup A$ kümesini $A = V_3$ için hesaplayın ve birleşim aksiyomunun $V_4$ içinde doğru olduğunu gösterin.
2. Bu aksiyomun $\{0, 1, \{1\}, \{1, \{1\}\}\}$ geçişken kümesinde yanlış olduğunu gösterin.
:::

::: exercise exr:absm-code {level=1}
$\{0, \{1\}\}$ kümesinin kodunu bulun. Hangi kümenin kodu 20'dir? Bu iki kümeden biri geçişken midir?
:::

::: exercise exr:absm-natural {level=1}
“$x$ bir doğal sayıdır” ifadesini bir $\Delta_0$ formülü olarak yazın. Sonra formülünüzün $x = \{1\}$ için yanlış olan parçasını bulun.
:::

::: exercise exr:absm-pairing-infinity {level=1}
Çiftleme aksiyomunun doğru, sonsuzluk aksiyomunun yanlış olduğu bir geçişken küme bulun. Böyle bir küme sonlu olabilir mi?
:::

::: exercise exr:absm-onto {level=2}
“$f$, $a$'dan $b$'ye örten bir fonksiyondur” ifadesini bir $\Delta_0$ formülü olarak yazın. Geçişken olmayan, $f, a, b$ elemanlarını içeren ve bu formülün $\mathbf{V}$ içinde doğru, $M'$ içinde yanlış olduğu bir $M'$ kümesi bulun.
:::

::: exercise exr:absm-countable {level=2}
$M \subseteq N$, ZFC'nin geçişken modelleri olsun.

1. $x \in M$, $M$ içinde sayılabilir olsun. $x$'in $N$ içinde sayılabilir olduğunu gösterin.
2. Sayılabilir bir $M$ ve $N = \mathbf{V}$ için karşıtın yanlış olabileceğini gösterin. $x$ için bir ordinal kullanın.
3. “$x$ sayılamazdır” hangi yönde geçer?
:::

::: exercise exr:absm-h-omega {level=2}
$H(\omega) = V_\omega$ olduğunu ispatlayın. ZFC'nin hangi aksiyomu bu kümede yanlıştır?
:::

::: exercise exr:absm-h-omega-one {level=2}
$|H(\omega_1)| = 2^{\aleph_0}$ olduğunu ispatlayın. Üst sınır için, $\omega$'dan $\{x\} \cup \operatorname{TC}(x)$ üzerine örten ve $f(0) = x$ olan bir $f$ fonksiyonu alın ve $x \in H(\omega_1)$ kümesini $\omega$ üzerindeki $\{(m, n) : f(m) \in f(n)\}$ bağıntısıyla kodlayın.
:::

::: exercise exr:absm-v-omega-one {level=2}
Yerine koyma aksiyomunun $V_{\omega_1}$ içinde yanlış olduğunu gösterin. $\omega$'nın bütün iyi sıralamalarının kümesini kullanın.
:::

::: exercise exr:absm-intersection {level=2}
$M$ ve $N$, çiftleme aksiyomunun doğru olduğu geçişken kümeler olsun.

1. Bütün $a, b \in M$ için $\{a, b\} \in M$ olduğunu ve aynısının $N$ için de geçerli olduğunu varsayalım. Çiftlemenin $M \cap N$ içinde doğru olduğunu gösterin.
2. $N_0 = \{0, 1, \{1\}\}$, $N_{n+1} = N_n \cup \{N_n\}$ ve $N = \bigcup_n N_n$ olsun. Çiftlemenin $\omega$ içinde ve $N$ içinde doğru, $\omega \cap N$ içinde yanlış olduğunu gösterin.
:::

::: exercise exr:absm-cofinality {level=2}
$M \subseteq N$, ZFC'nin geçişken modelleri ve $\lambda \in M$ bir limit ordinal olsun.

1. $\operatorname{cf}^N(\lambda) \le \operatorname{cf}^M(\lambda)$ olduğunu gösterin. Demek ki “$\lambda$ bir düzenli kardinaldir” ifadesi $N$'den $M$'ye, aşağıya geçer.
2. İki kofinalitenin farklı olduğu bir örnek verin.
:::

::: exercise exr:absm-height {level=2}
$M$ bir geçişken küme ve $\alpha$, $M$'de olmayan en küçük ordinal olsun.

1. $\alpha = M \cap \mathbf{Ord}$ olduğunu gösterin. $\alpha$'yı $M = V_{\omega + \omega}$ için ve $M = H(\omega_1)$ için bulun.
2. Kuvvet kümesi aksiyomu dışında ZF'nin aksiyomları $M$ içinde doğru olsun. $\alpha$'nın ordinallerin toplamı, çarpımı ve kuvveti altında kapalı olduğunu gösterin. $\alpha$, $\omega^\omega$ olabilir mi?
:::

::: exercise exr:absm-compute {level=2 compute=true}
$V_4$'ün en çok 6 elemanlı, boş olmayan bir geçişken alt kümesi küçük bir modeldir. Bu kümeleri bir programla listeleyin ya da `examples/F9/models` paketini kullanın. Her büyüklükten kaç tane vardır? Her aksiyom bunların kaçında doğrudur? Hangileri en fazla sayıda aksiyomu sağlar?
:::

::: exercise exr:absm-lean {level=2 lean=true}
Mathlib sıralı ikiliyi `ZFSet.pair x y = {{x}, {x, y}}` ile tanımlar. `ZFSet.rank_singleton` ve `ZFSet.rank_pair` lemmaları $\{x\}$ ve $\{x, y\}$ kümelerinin ranklarını verir. `ZFSet.pair x y` kümesinin rankının $\max(\operatorname{rank}(x), \operatorname{rank}(y)) + 2$ olduğunu Lean'de ispatlayın.
:::

::: exercise exr:absm-wrong-numbers {level=3}
$\Lambda$, ZF teoremlerinin genişleme ve sonsuzluk aksiyomlarını içeren ve yeterince uzun olan sonlu bir listesi olsun. $(M, E)$, üzerinde bir bağıntı bulunan ve $\Lambda$'nın doğru olduğu bir küme olsun. $(M, E)$'nin $\omega$ olarak aldığı eleman için $\omega^M$ yazın. $M$'nin $n \mathrel{E} \omega^M$ olan $n$ elemanları, $E$ bağıntısıyla birlikte, $\omega$'ya izomorf değilse modelin doğal sayıları yanlıştır.

1. $E$ bağıntısı iyi temelli olan bir modelin doğal sayılarının yanlış olmadığını gösterin.
2. Kompaktlık teoremini kullanarak $\Lambda$'nın, doğal sayıları yanlış olan bir modelinin bulunduğunu gösterin.
:::

::: exercise exr:absm-inaccessible-ctm {level=3}
Bir erişilemez kardinal varsa, ZFC'nin bütün aksiyomlarının doğru olduğu sayılabilir bir geçişken kümenin var olduğunu gösterin. İspat, bunun bir küme hakkında tek bir cümle olmasına nerede ihtiyaç duyar?
:::

::: exercise exr:absm-least-model {level=3}
Bir $V_\alpha$'nın ZFC'nin modeli olduğunu varsayalım ve $\alpha$ böyle ordinallerin en küçüğü olsun. $\operatorname{cf}(\alpha) = \omega$ olduğunu ispatlayın. Kofinalite daha büyükse, $\alpha$'nın altında öyle $\beta_0 < \beta_1 < \cdots$ ordinalleri kurun ki bunların en küçük üst sınırı $\beta$ için $V_\beta \preccurlyeq V_\alpha$ olsun.
:::

::: exercise exr:absm-quine-atom {level=4 source=rieger1957}
ZF içinde çalışıyoruz ve $x = \{x\}$ olan bir küme içeren bir dünya kuruyoruz. $F$, $0$ ile $1$'i birbiriyle değiştiren ve diğer bütün kümeleri yerinde bırakan sınıf fonksiyonu olsun. Yeni bir bağıntıyı $x \mathrel{E} y \iff x \in F(y)$ ile tanımlayın. Bir $\varphi$ formülü için $\varphi^E$, $\varphi$'de $\in$ yerine $E$ yazılarak elde edilen formül olsun.

1. $x \mathrel{E} 0$ olan tek kümenin $x = 0$ olduğunu gösterin. Yeni dünyada hangi küme boştur?
2. Her $s$ kümesi için, bütün $x$'ler için $x \mathrel{E} y \iff x \in s$ olacak şekilde tek bir $y$ bulunduğunu gösterin. Buradan genişleme aksiyomunun $E$ için doğru olduğu sonucunu çıkarın.
3. $\sigma^E$'yi çiftleme, birleşim, kuvvet kümesi, ayırma ve yerine koyma için ispatlayın.
4. $\sigma^E$'yi sonsuzluk için ispatlayın. Seçim aksiyomu doğruysa, onu $E$ için ayrık aileler biçiminde ispatlayın.
5. Şu sonucu çıkarın: ZF tutarlıysa, temel aksiyomu olmadan ZF, $\exists x\, (x = \{x\})$ cümlesiyle tutarlıdır.
:::

## Konuşalım

- Sayılabilir bir kümenin, gerçek sayı doğrusunun sayılamaz olduğunu nasıl söyleyebildiğini bir arkadaşınıza açıklayın. Bu kümede hangi fonksiyon eksiktir?
- Günlük matematiğinizdeki hangi kavramlar mutlaktır, hangileri değildir? Bunlardan on tanesini sınıflandırın.
- *Öğretin.* Genişleme aksiyomunun bir geçişken kümede neden doğru olduğunu ve çiftlemenin neden sağlanmadığını $V_4$ ile gösterin.
- Proje: En çok 4 elemanlı geçişken kümeleri çizin ve her birinde hangi aksiyomların doğru olduğunu işaretleyin.
