---
title: Saf denklemler
source: content/A5-galois-theory/08-radicals/02-kumm-pure.md
source_hash: "46fb98ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köklerle çözülen en basit denklemler $x^n = a$ biçimindeki saf denklemlerdir. Bu kısımda onların Galois gruplarını buluruz. Taban cisim $n$. dereceden birim kökleri içeriyorsa grup devirlidir. $\mathbb{Q}$ üzerinde birim kökler de eklenmelidir ve $x^5 - 2$ için grubun mertebesi 20'dir.

## Birim kökleri içeren bir cisim üzerinde

$n \geq 1$ olsun. Bir $K$ cisminde ilkel $n$. dereceden birim kök, mertebesi tam olarak $n$ olan bir $\zeta \in K^\times$ elemanıdır. $K$ böyle bir eleman içeriyorsa $1, \zeta, \dots, \zeta^{n-1}$, $x^n - 1$ polinomunun $n$ farklı kökü olur, yani tüm kökleri bunlardır. $\mathbb{C}$ içinde $\zeta_n = e^{2\pi i/n}$ alırız. $\alpha^n = a \neq 0$ ise $x^n - a$ polinomunun kökleri $\alpha, \zeta\alpha, \dots, \zeta^{n-1}\alpha$ olur.

::: theorem thm:kumm-pure (Birim kökleri içeren bir cisim üzerinde saf denklemler)
$K$, ilkel $n$. dereceden bir $\zeta$ birim kökünü içeren, karakteristiği 0 olan bir cisim olsun. $a \in K$, $a \neq 0$ olsun ve $\alpha^n = a$ olmak üzere $L = K(\alpha)$ alalım. O zaman:

1. $L$, $x^n - a$ polinomunun bir parçalanma cismidir ve $L/K$ Galois'dır.
2. Her $\sigma \in \operatorname{Gal}(L/K)$ için $\sigma(\alpha) = \zeta^{k_\sigma}\alpha$ olacak biçimde tek bir $k_\sigma \in \mathbb{Z}/n$ vardır. $\sigma \mapsto k_\sigma$ dönüşümü, $\operatorname{Gal}(L/K) \to \mathbb{Z}/n$ yönünde birebir bir homomorfizmadır.
3. Böylece $\operatorname{Gal}(L/K)$, $n$'yi bölen bir $d$ mertebesinde devirlidir, $[L : K] = d$ olur ve $\alpha^d \in K$ sağlanır. Özel olarak, ancak ve ancak $x^n - a$ polinomu $K$ üzerinde indirgenemez ise $d = n$ olur.
:::

::: proof
1. $\zeta^k\alpha$ köklerinin hepsi $L$ içindedir ve $\alpha \neq 0$ olduğundan birbirinden farklıdır. Dolayısıyla $L$, ayrılabilir $x^n - a$ polinomunun bir parçalanma cismidir ve @thm:ftgt-galois-equiv gereğince $L/K$ Galois'dır.
2. $\sigma(\alpha)$, $x^n - a$ polinomunun bir köküdür, bu yüzden $n$ modülünde tek bir $k$ için $\sigma(\alpha) = \zeta^k\alpha$ olur. $\sigma$, $\zeta \in K$ elemanını sabit bıraktığından
$$ \sigma\tau(\alpha) = \sigma(\zeta^{k_\tau}\alpha) = \zeta^{k_\tau}\zeta^{k_\sigma}\alpha , $$
yani $k_{\sigma\tau} = k_\sigma + k_\tau$ olur. $k_\sigma = 0$ ise $\sigma$, $\alpha$'yı ve $K$'yı sabit bırakır, dolayısıyla $\sigma$, $L = K(\alpha)$ üzerinde birim dönüşümdür.
3. Devirli $\mathbb{Z}/n$ grubunun bir alt grubu, $n$'yi bölen bir $d$ mertebesinde devirlidir. O zaman @thm:ftgt-galois-equiv gereğince $[L : K] = \lvert\operatorname{Gal}(L/K)\rvert = d$ olur. $\sigma$ grubu üretsin. Görüntüsü $k_\sigma$'nın $\mathbb{Z}/n$ içindeki mertebesi $d$'dir, yani $dk_\sigma \equiv 0 \pmod n$ ve
$$ \sigma(\alpha^d) = \zeta^{dk_\sigma}\alpha^d = \alpha^d . $$
Demek ki $\alpha^d$ bütün grup tarafından sabit bırakılır ve @thm:ftgt-galois-equiv gereğince $\alpha^d \in K$ olur. Son olarak, $x^n - a$ polinomu ancak ve ancak $\alpha$'nın $K$ üzerindeki derecesi $n$ ise, yani $d = n$ ise indirgenemezdir.
:::

::: lean thm:kumm-pure
:::

::: definition def:kumm-kummer (Kummer genişlemesi)
$K$, ilkel bir $n$. dereceden birim kök içeren, karakteristiği 0 olan bir cisim olsun. $\alpha^n \in K$ olan bir $K(\alpha)/K$ genişlemesine $n$ üslü bir **Kummer genişlemesi** (Kummer extension) denir.
:::

::: lean def:kumm-kummer
:::

::: example ex:kumm-pure-examples (Üç saf denklem)
1. $K = \mathbb{Q}(\omega)$ üzerinde $x^3 - 2$ polinomu indirgenemezdir: $K$ içinde bir kök olsaydı bu kökün $\mathbb{Q}$ üzerinde derecesi en çok 2 olurdu, oysa $\sqrt[3]{2}$'nin derecesi 3'tür. Dolayısıyla $\operatorname{Gal}(K(\sqrt[3]{2})/K)$, $\sqrt[3]{2} \mapsto \omega\sqrt[3]{2}$ ile üretilen, mertebesi 3 olan devirli bir gruptur.
2. $K = \mathbb{Q}(i)$ üzerinde, $\zeta = i$ ve $n = 4$ ile $a = 4$ ve $\alpha = \sqrt 2$ alın. Burada $d = 2$ olur ve gerçekten $\alpha^2 = 2 \in K$ ile $x^4 - 4 = (x^2 - 2)(x^2 + 2)$ sağlanır.
3. $K = \mathbb{Q}(i)$ üzerinde $\mathbb{Q}(\sqrt[4]{2}, i)$ cisminin $\mathbb{Q}$ üzerinde derecesi 8'dir (Bölüm 6), yani $K$ üzerinde derecesi 4'tür. Böylece $x^4 - 2$, $K$ üzerinde indirgenemezdir ve grup, $\sqrt[4]{2} \mapsto i\sqrt[4]{2}$ ile üretilen, mertebesi 4 olan devirli bir gruptur.
:::

## Rasyonel sayılar üzerinde $x^5 = 2$ denklemi

$\mathbb{Q}$ üzerinde birim kökler eksiktir ve grup büyür. $\alpha = \sqrt[5]{2}$ gerçek beşinci kök, $\zeta = \zeta_5$ olsun. $x^5 - 2$ polinomunun beş kökü, $k \in \mathbb{Z}/5$ için $\alpha_k = \zeta^k\alpha$ olup düzgün bir beşgenin köşeleridir (@fig:kumm-x5-minus-2-roots).

::: figure fig:kumm-x5-minus-2-roots {fig=a5-kumm-x5-minus-2-roots width=0.7}
$x^5 - 2$ polinomunun beş kökü $\alpha_k = \zeta^k\alpha$, yarıçapı $\alpha = \sqrt[5]{2} \approx 1.1487$ olan çember üzerinde düzgün bir beşgen oluşturur. Gerçek kök $\alpha_0$ pozitif eksen üzerindedir. Karmaşık eşlenik alma, $\alpha_1$ ile $\alpha_4$'ün ve $\alpha_2$ ile $\alpha_3$'ün yerini değiştirir.
:::

::: proposition prop:kumm-x5-minus-2 (x⁵ − 2 polinomunun Galois grubu) {lean="none: the statement is a computation in the splitting field of x^5 - 2 over Q, which Mathlib does not carry out"}
$x^5 - 2$ polinomunun $L = \mathbb{Q}(\alpha, \zeta)$ parçalanma cisminin $\mathbb{Q}$ üzerinde derecesi 20'dir. Her $\sigma \in \operatorname{Gal}(L/\mathbb{Q})$ için bir $a \in (\mathbb{Z}/5)^\times$ ve bir $b \in \mathbb{Z}/5$ ile $\sigma(\zeta) = \zeta^a$ ve $\sigma(\alpha) = \zeta^b\alpha$ olur, sonra $\sigma(\alpha_k) = \alpha_{ak + b}$ olur. $\sigma$'yı $k \mapsto ak + b$ dönüşümüne götüren eşleme, $\operatorname{Gal}(L/\mathbb{Q})$ grubundan, $\mathbb{Z}/5$ üzerinde $a \neq 0$ olan $k \mapsto ak + b$ dönüşümlerinin $F_{20}$ grubuna bir izomorfizmadır.
:::

::: proof
2 asalı için Eisenstein ölçütü (@thm:irrt-eisenstein) gereğince $x^5 - 2$ indirgenemezdir, dolayısıyla $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 5$ olur. @lem:rcc-prime-power gereğince $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 4$ olur. Kule yasası gereğince ikisi de $[L : \mathbb{Q}]$'yu böler, yani 20 onu böler. Ancak $L = \mathbb{Q}(\zeta)(\alpha)$ ve $\alpha$'nın $\mathbb{Q}(\zeta)$ üzerinde derecesi en çok 5'tir, dolayısıyla $[L : \mathbb{Q}] \leq 20$ olur. Buradan $[L : \mathbb{Q}] = 20$ ve Galois grubu $G$'nin 20 elemanı olduğu çıkar.

Her $\sigma \in G$, $\zeta$'yı ilkel bir beşinci birim köke, yani $a \neq 0$ olmak üzere $\zeta^a$'ya, $\alpha$'yı ise bir $\zeta^b\alpha$ köküne götürür. O zaman $\sigma(\alpha_k) = \sigma(\zeta)^k\sigma(\alpha) = \zeta^{ak + b}\alpha = \alpha_{ak + b}$ olur. Yani $\sigma$, indisler üzerinde $k \mapsto ak + b$ biçiminde etki eder. Bu bir homomorfizmadır, çünkü otomorfizmaların bileşkesi, kökler üzerindeki etkilerinin bileşkesidir. Birebirdir, çünkü $\sigma$, $\sigma(\alpha)$ ve $\sigma(\zeta)$ ile belirlenir. İki grubun da 20 elemanı olduğundan bu bir izomorfizmadır.
:::

$F_{20}$ grubunun, $T = \{k \mapsto k + b\}$ ötelemelerinden oluşan, mertebesi 5 olan devirli bir normal alt grubu vardır ve $F_{20}/T \cong (\mathbb{Z}/5)^\times$ mertebesi 4 olan devirli bir gruptur. Dolayısıyla $F_{20}$ çözülebilirdir ve türetilmiş serisi $F_{20} \supset T \supset 1$ olur. Eşleniklik farkıyla alt grupları şunlardır: aşikâr grup, mertebesi 2 olan $\{k \mapsto \pm k\}$, mertebesi 4 olan $\{k \mapsto ak\}$, mertebesi 5 olan $T$, mertebesi 10 olan $D_5 = \{k \mapsto \pm k + b\}$ ve $F_{20}$'nin kendisi. Temel teoreme göre her birinin bir sabit cismi vardır:

- $k \mapsto ak$ dönüşümleri $\alpha_0 = \alpha$'yı sabit bırakır ve oluşturdukları grubun mertebesi 4 $= [L : \mathbb{Q}(\alpha)]$ olduğundan sabit cisimleri tam olarak $\mathbb{Q}(\alpha)$'dır;
- ötelemeler $\zeta$'yı sabit bırakır, dolayısıyla derecesi 4 $= 20/5$ olan $\mathbb{Q}(\zeta)$'yı sabit bırakır;
- $D_5$, $\sqrt 5 = \zeta - \zeta^2 - \zeta^3 + \zeta^4$ elemanını sabit bırakır, çünkü $a = \pm 1$ iken $\{\zeta, \zeta^4\}$ ve $\{\zeta^2, \zeta^3\}$ kümeleri kendilerine gider, dolayısıyla $D_5$, $\mathbb{Q}(\sqrt 5)$'i sabit bırakır;
- $k \mapsto \pm k$ dönüşümleri $\alpha$'yı ve $\sqrt 5$'i sabit bırakır, dolayısıyla derecesi $10$ olan $\mathbb{Q}(\alpha, \sqrt 5)$'i sabit bırakır.

$k \mapsto -k$ dönüşümü karmaşık eşlenik almadır. @fig:kumm-f20-lattices içindeki resim iki kafesi gösterir.

::: figure fig:kumm-f20-lattices {fig=a5-kumm-f20-lattices width=0.95}
Solda: $F_{20}$ grubunun eşleniklik farkıyla alt grupları ve mertebeleri; normal olanlar $1$, $T$, $D_5$ ve $F_{20}$ işaretlidir. Sağda: $\mathbb{Q}$ ile $L = \mathbb{Q}(\sqrt[5]{2}, \zeta_5)$ arasındaki karşılık gelen cisimler ve onların $\mathbb{Q}$ üzerindeki dereceleri. Mertebesi 4 olan alt grup $\mathbb{Q}(\sqrt[5]{2})$'ye karşılık gelir ve beş eşleniği beş $\mathbb{Q}(\alpha_k)$ cismine karşılık gelir.
:::

Aynı argüman, karakteristiği 0 olan bir $K$ cisminde her $n$ ve her $a \neq 0$ için işler. $\alpha$, $x^n - a$ polinomunun bir kökü, $\zeta$ ilkel bir $n$. dereceden birim kök ve $\alpha_k = \zeta^k\alpha$ olsun. O zaman $K(\alpha, \zeta)$ cisminin $K$ üzerindeki her otomorfizması, indisler üzerinde $c \in (\mathbb{Z}/n)^\times$ ve $b \in \mathbb{Z}/n$ ile $k \mapsto ck + b$ biçiminde etki eder. Yani $x^n - a$ polinomunun Galois grubu, bu dönüşümlerin grubunun, yani A3'teki $\mathbb{Z}/n \rtimes (\mathbb{Z}/n)^\times$ [[semidirect-product|yarı direkt çarpım]] grubunun bir alt grubudur. Bu grup çözülebilirdir: ötelemeler değişmeli bir normal alt grup, bölüm grubu ise değişmelidir. Dolayısıyla her saf denklemin Galois grubu çözülebilirdir (@thm:solv-closure).

::: check chk:kumm-pure
1. $\mathbb{Q}(\omega)$ üzerinde $x^3 - 5$ polinomunun Galois grubu nedir? $x^3 - 8$ polinomununki nedir?
2. $\mathbb{Q}(i)$ üzerinde $x^4 + 4$ için $d$'yi bulun ve bir $\alpha$ kökü için $\alpha^d \in \mathbb{Q}(i)$ olduğunu kontrol edin.
3. $F_{20}$ içinde $k \mapsto 2k + 1$ ile $k \mapsto 3k$ dönüşümlerinin bileşkesini iki sırayla da hesaplayın.
:::
