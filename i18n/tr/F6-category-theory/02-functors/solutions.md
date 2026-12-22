---
title: Çözümler
source: content/F6-category-theory/02-functors/solutions.md
source_hash: "757b7f68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fnt-functors
1. $\{\pm 1\}$ grubu değişmelidir, bu yüzden kendi değişmelileştirmesidir. $S_3$'ün komütatör alt grubu $A_3$'tür, bu yüzden funktör, transpozisyonların yan kümesini $-1$'e gönderen $S_3/A_3 \to \{\pm 1\}$ dönüşümünü verir. Bu bir izomorfizmadır.
2. $n \mapsto 3n$ dönüşümü $(\mathbb{Z}, +)$ için bir homomorfizmadır, bu yüzden birim eleman $0$'ı $0$'a, bir bileşke $m + n$'yi $3m + 3n$'ye gönderir. Bu bir funktördür. $n \mapsto n + 1$ dönüşümü birim eleman $0$'ı $1$'e gönderir ve $1$ birim eleman değildir, bu yüzden funktör değildir.
3. Çember ve sekiz şekli yol bağlantılıdır, bu yüzden $\pi_0$ her birini $1$ elemanlı bir kümeye gönderir. Ayrık iki çemberin $2$ yol bileşeni vardır. $1$ ve $2$ elemanlı kümeler izomorf değildir, bu yüzden @prop:fnt-preserves-iso gereğince bu uzaylar homeomorf değildir.
:::

::: answer chk:fnt-contravariant
1. $T$'nin matrisi, satırları $(0, -1)$ ve $(1, 0)$ olan matristir. $T'$'nin dual tabandaki matrisi onun devriğidir, satırları $(0, 1)$ ve $(-1, 0)$'dır. Demek ki $T'$, diğer yönde bir dik açı kadar dönmedir.
2. $f^{-1}(3\mathbb{Z}) = \{n : 2n \in 3\mathbb{Z}\} = 3\mathbb{Z}$, çünkü $3$, ancak ve ancak $n$'yi bölüyorsa $2n$'yi böler. Doğrudan görüntü $f(3\mathbb{Z}) = 6\mathbb{Z}$'dir.
3. $h \colon \{0, 1\} \to Y$ dönüşümü $(h(0), h(1))$ ikilisidir, bu yüzden $\operatorname{Hom}(\{0, 1\}, Y)$ ile $Y \times Y$ arasında birebir örten bir fonksiyon vardır. $h \mapsto g \circ h$ dönüşümü $(y_0, y_1) \mapsto (g(y_0), g(y_1))$ olur.
:::

::: answer chk:fnt-full-faithful
1. Sadıktır: altta yatan toplamsal dönüşümü aynı olan iki halka homomorfizması eşittir. Tam değildir: $n \mapsto 2n$, değişmeli gruplar arasında bir $\mathbb{Z} \to \mathbb{Z}$ homomorfizmasıdır ve bir halka homomorfizması değildir, çünkü $1$'i $2$'ye gönderir.
2. Bir ön sıralamanın kategorisinde iki nesne arasında en çok bir morfizma vardır. En çok bir elemanlı bir kümeden çıkan dönüşüm her zaman birebirdir.
3. Hayır. $S_3$'ün değişmelileştirmesi $S_3/A_3$'tür. $S_3$'ün birim dönüşümü ile $(1\,2)$ ile eşleme farklı $S_3 \to S_3$ homomorfizmalarıdır ve ikisi de $S_3/A_3$'ün birim dönüşümünü doğurur, çünkü $g$'nin bir eşleniği, komütatör alt grubuna göre $g$'ye denktir.
:::

::: answer chk:fnt-actions
1. İki funktör de tek nesneyi $G$ kümesine gönderir. Soldan çarpmada $g$ elemanı $x \mapsto gx$ dönüşümüne gider. Eşlemede $x \mapsto g x g^{-1}$ dönüşümüne gider.
2. $s \circ s = 1_X$ olacak biçimde bir $s \colon X \to X$ dönüşümü olan bir $X$ kümesi, yani bir involüsyonu olan bir küme.
3. $\{0, 1, 2\} \to \{0, 1, 2, 3, 4, 5\}$ içerme dönüşümü.
:::

::: answer chk:fnt-natural
1. Üst yol $\mathcal{P}(f)(\eta_{\{1, 2\}}(1)) = f(\{1\}) = \{a\}$'dır. Alt yol $\eta_{\{a\}}(f(1)) = \{a\}$'dır. İki yol aynı sonucu verir.
2. İkisi için de evet. Birim dönüşümler $f \circ 1_X = 1_Y \circ f$ verir. $t_X \colon X \to \{\ast\}$ dönüşümleri için sabit funktör $f$'yi $\{\ast\}$'in birim dönüşümüne gönderir ve $t_Y \circ f = t_X$'tir, çünkü ikisi de tek elemanlı bir kümeye giden dönüşümlerdir.
3. Matrisin determinantı $2 - 1 = 1$'dir ve $f(1) = 1$'dir. Önce elemanları indirgemek aynı matrisi $\mathbb{Z}/5$ üzerinde verir, determinantı $2 \cdot 1 - 1 \cdot 1 = 1$'dir. İki yol da $1 \in (\mathbb{Z}/5)^{\times}$ verir.
:::

::: answer chk:fnt-functor-categories
1. Bir nesne, @chk:fnt-actions içindeki gibi, bir $s$ involüsyonu olan bir $X$ kümesidir. $(X, s)$'den $(Y, t)$'ye bir morfizma, $a \circ s = t \circ a$ olan bir $a \colon X \to Y$ dönüşümüdür.
2. @thm:fnt-componentwise-iso gereğince, ancak ve ancak $a_0$ ve $a_1$ ikisi de birebir örten ise.
3. $(H\alpha)_X = H(\alpha_X) \colon HF(X) \to HG(X)$. $f \colon X \to Y$ için $H$'yi $\alpha$'nın karesine uygulayın: $HG(f) \circ H(\alpha_X) = H(G(f) \circ \alpha_X) = H(\alpha_Y \circ F(f)) = H(\alpha_Y) \circ HF(f)$.
:::

::: answer chk:fnt-cat
1. Bir $\mathsf{2} \to \mathsf{2}$ funktörü, @exr:fnt-monotone gereğince, $\{0 \le 1\}$ üzerinde monoton bir dönüşümdür. $3$ tane vardır: iki sabit dönüşüm ve birim dönüşüm. $0$ ile $1$'in yerlerini değiştiren dönüşüm monoton değildir. $\mathsf{Cat}$ içinde yalnızca birim dönüşüm bir izomorfizmadır.
2. $\operatorname{Hom}(f, g)(h) = 1_{\mathbb{N}} \circ h \circ f$, yani $0 \mapsto h(1) = 6$ olan $\{0\} \to \mathbb{N}$ dönüşümü.
3. Evet. $f \colon X \to X'$ ve $g \colon Y \to Y'$ dönüşüm çifti, $f \times g \colon X \times Y \to X' \times Y'$, $(x, y) \mapsto (f(x), g(y))$ dönüşümüne gider. Dönüşüm her koordinata ayrı ayrı etki ettiği için yasalar sağlanır.
:::

## Alıştırmalar

::: solution exr:fnt-forget-faithful
Altta yatan dönüşümü aynı olan iki homomorfizma eşittir, bu yüzden $U$ sadıktır. Tam değildir: $\mathbb{Z}/2$'nin $0$ ile $1$'in yerlerini değiştiren dönüşümü bir homomorfizma değildir, çünkü $0$'ı sabit tutmaz. İki farklı grubun altta yatan kümesi aynı olabilir: $\mathbb{Z}/4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$ ikisi de $\{0, 1, 2, 3\}$ kümesi üzerine kurulabilir. Yani $U$ nesneler üzerinde birebir değildir.
:::

::: solution exr:fnt-monotone
$F \colon P \to Q$ funktörü elemanlar üzerinde bir dönüşümdür ve $x \le y$ için bir $F(x) \to F(y)$ morfizması, yani $F(x) \le F(y)$ verir. Demek ki $F$ monotondur. Tersine, monoton bir dönüşüm her $x \le y$ morfizmasını tek $F(x) \le F(y)$ morfizmasına gönderir. $Q$'da iki nesne arasında en çok bir morfizma bulunduğu için yasalar sağlanır. Funktör ancak ve ancak $F(x) \le F(y)$ olması $x \le y$ olmasını gerektiriyorsa tamdır.
:::

::: solution exr:fnt-mod-two
Bir $f \colon A \to B$ homomorfizması $2a$'yı $2f(a)$'ya gönderir, bu yüzden $f(2A) \subseteq 2B$ olur ve $f$, $\bar f \colon A/2A \to B/2B$, $a + 2A \mapsto f(a) + 2B$ dönüşümünü doğurur. Birim dönüşüm birim dönüşümü doğurur ve $\overline{g \circ f} = \bar g \circ \bar f$'dir, çünkü ikisi de $a + 2A$'yı $g(f(a)) + 2C$'ye gönderir. Funktör $\mathbb{Z}$'yi $\mathbb{Z}/2$'ye gönderir. $\mathbb{Z}/6$ içinde $2A = \{0, 2, 4\}$'tür, bu yüzden bölüm grubu $\mathbb{Z}/2$'dir. $\mathbb{Z}/2 \times \mathbb{Z}/4$ içinde $2A = \{0\} \times \{0, 2\}$'dir, bu yüzden bölüm grubu $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir.
:::

::: solution exr:fnt-identity-constant
Birim funktör $1_X$'i $1_X$'e, $g \circ f$'yi $g \circ f$'ye gönderir. Sabit funktör her nesneyi $D$'ye, her morfizmayı $1_D$'ye gönderir. O zaman $1_X \mapsto 1_D$ ve $g \circ f \mapsto 1_D = 1_D \circ 1_D$ olur. $\operatorname{Hom}(X, Y)$'nin tamamı $1_D$'ye gittiği için, sabit funktör ancak ve ancak $\mathcal{C}$'nin her $\operatorname{Hom}(X, Y)$ kümesi en çok bir elemanlı ise sadıktır. Yani ancak ve ancak $\mathcal{C}$ bir ön sıralama ise sadıktır.
:::

::: solution exr:fnt-split-mono
$r \circ m = 1$ ise $F(r) \circ F(m) = F(1) = 1$ olur, bu yüzden $F(m)$ parçalanan bir monomorfizmadır. Şimdi $F$ tam ve sadık olsun ve $F(f) \colon F(X) \to F(Y)$ morfizmasının tersi $h$ olsun. $F$ tam olduğu için bir $g \colon Y \to X$ için $h = F(g)$'dir. O zaman $F(g \circ f) = h \circ F(f) = 1 = F(1_X)$ olur ve $F$ sadık olduğu için $g \circ f = 1_X$'tir. Aynı biçimde $f \circ g = 1_Y$'dir. Demek ki $f$ bir izomorfizmadır.
:::

::: solution exr:fnt-pi0
$x$'in yol bileşenini $[x]$ ile yazın. $[x] = [x']$ ise $x$'ten $x'$'ye bir $p$ yolu vardır ve $f \circ p$, $f(x)$'ten $f(x')$'ye bir yoldur. Yani $\pi_0(f)([x]) = [f(x)]$ iyi tanımlıdır. Sonra $\pi_0(1_X)[x] = [x]$ ve $\pi_0(g \circ f)[x] = [g(f(x))] = \pi_0(g)(\pi_0(f)[x])$'dir.

Düzlem yol bağlantılıdır, bu yüzden $\pi_0(\mathbb{R}^2)$'nin $1$ elemanı vardır. $(a, b) \neq (0, 0)$ olmak üzere $\ell(x, y) = ax + by + c$ için $L = \{\ell = 0\}$ olsun. $\{\ell > 0\}$ ve $\{\ell < 0\}$ yarı düzlemleri dışbükeydir, bu yüzden yol bağlantılıdır. Birinden diğerine giden bir yol, sıfır olmadan işaret değiştiren sürekli bir $\ell \circ p$ fonksiyonu verirdi ve bu ara değer teoremine aykırıdır. Yani $\pi_0(\mathbb{R}^2 \setminus L)$'nin $2$ elemanı vardır ve uzaylar, @prop:fnt-preserves-iso gereğince, homeomorf değildir.
:::

::: solution exr:fnt-discrete
$\mathcal{I}$'nın tek morfizmaları birim dönüşümlerdir ve $1_i$ için kare $\alpha_i \circ 1 = 1 \circ \alpha_i$'dir. Yani her aile doğaldır. Örnekte $\{0, 1\} \to \{0, 1, 2\}$ için $3^2 = 9$ dönüşüm ve $\{0\} \to \{0, 1\}$ için $2^1 = 2$ dönüşüm vardır, yani $9 \cdot 2 = 18$ doğal dönüşüm vardır.
:::

::: solution exr:fnt-singleton
$f \colon X \to Y$ ve $x \in X$ için $\mathcal{P}(f)(\eta_X(x)) = f(\{x\}) = \{f(x)\} = \eta_Y(f(x))$'dir. $\mathcal{P} \Rightarrow 1_{\mathsf{Set}}$ doğal dönüşümünün bir $\mathcal{P}(\varnothing) \to \varnothing$ bileşeni olurdu. Ama $\mathcal{P}(\varnothing) = \{\varnothing\}$ tek elemanlıdır ve tek elemanlı bir kümeden boş kümeye dönüşüm yoktur. Yani doğal olsun olmasın bir dönüşüm ailesi bile yoktur.
:::

::: solution exr:fnt-ab-full
Değişmeli gruplar arasındaki bir homomorfizma $\mathsf{Ab}$ içinde de $\mathsf{Grp}$ içinde de aynı şeydir, bu yüzden içerme her hom-kümesi üzerinde birebir örtendir: tam ve sadıktır. Aynı nedenle $\mathsf{CRing} \to \mathsf{Ring}$ de tam ve sadıktır. $\mathsf{Ring} \to \mathsf{Ab}$ unutkan funktörü, @chk:fnt-full-faithful gereğince, sadıktır ve tam değildir.
:::

::: solution exr:fnt-count-nats
1. Burada $G(u)$ birim dönüşümdür, bu yüzden koşul $a_0 = a_1 \circ u$'dur. $4$ tane olan $a_1 \colon \{0, 1\} \to \{0, 1\}$ dönüşümlerinin her biri tek bir $a_0$ verir. Değerler sırayla yazılırsa: $a_1 = (0, 1)$ için $a_0 = (0, 0, 1)$; $a_1 = (1, 0)$ için $a_0 = (1, 1, 0)$; $a_1 = (0, 0)$ için $a_0 = (0, 0, 0)$; $a_1 = (1, 1)$ için $a_0 = (1, 1, 1)$. Yani $4$ tane vardır.
2. Koşul $x = 0, 1, 2$ için $u(a_0(x)) = a_1(u(x))$'tir. Yani $a_0(x)$, $u^{-1}(a_1(u(x)))$ içinde olmalıdır ve $u^{-1}(0) = \{0, 1\}$ kümesinin $2$, $u^{-1}(1) = \{2\}$ kümesinin $1$ elemanı vardır. $a_1 = (0, 1)$ için: $a_0$ için $2 \cdot 2 \cdot 1 = 4$ seçim. $a_1 = (0, 0)$ için: $2 \cdot 2 \cdot 2 = 8$. $a_1 = (1, 1)$ için: $1$. $a_1 = (1, 0)$ için: $1 \cdot 1 \cdot 2 = 2$. Toplam $4 + 8 + 1 + 2 = 15$'tir.
3. Paketin `TestSetNats` testi iki funktörü de `SetFunctor` türünde değerler olarak kurar ve `SetNats(F, F)` değerinin $15$, `SetNats(F, G)` değerinin $4$ olduğunu kontrol eder.
:::

::: solution exr:fnt-lean-iso
Sol tarafı tek bir bileşkenin görüntüsü olarak yazın, bileşkeyi sadeleştirin ve funktörün birim yasasını kullanın:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map f ≫ F.map (inv f) = 𝟙 (F.obj X) := by
  rw [← F.map_comp, IsIso.hom_inv_id, F.map_id]

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map (inv f) ≫ F.map f = 𝟙 (F.obj Y) := by
  rw [← F.map_comp, IsIso.inv_hom_id, F.map_id]
```

Kitabın gösteriminde ilk ifade $F(f^{-1}) \circ F(f) = 1_{F(X)}$'tir. İki ifade birlikte $F(f^{-1})$'in $F(f)$'nin tersi olduğunu söyler. Bu da @prop:fnt-preserves-iso önermesidir.
:::

::: solution exr:fnt-no-dual-fields
$x^2 - 1$ polinomunun $K$ içinde en çok $1$ ve $-1$ olmak üzere $2$ kökü vardır. Yani $K$'nin en çok $3$ elemanı $0$'dır ya da karesi $1$'dir ve $3$'ten çok elemanlı bir cismin, $c \neq 0$ ve $c^2 \neq 1$ olan bir $c$ elemanı vardır. $V = W = K$ ve bir izomorfizma olan $T(x) = cx$ alın. O zaman $T'(\psi) = c\psi$ olur ve doğallık $\theta_V(v) = T'(\theta_V(Tv)) = c^2 \theta_V(v)$ verir. Yani $(c^2 - 1)\theta_V(v) = 0$ ve $\theta_V = 0$ olur, bu bir çelişkidir. $K$'nin büyüklüğü $c$'yi bulmak için kullanılır. $\mathbb{F}_2$ ve $\mathbb{F}_3$ içinde sıfırdan farklı her $c$ için $c^2 = 1$'dir ve bu sav işlemez.
:::

::: solution exr:fnt-mono-components
$\alpha \circ \beta = \alpha \circ \gamma$ olacak biçimde $\beta, \gamma \colon H \Rightarrow F$ olsun. Dikey bileşke bileşenlerle hesaplanır, bu yüzden her $X$ için $\alpha_X \circ \beta_X = \alpha_X \circ \gamma_X$'tir. $\alpha_X$ bir monomorfizma olduğu için $\beta_X = \gamma_X$'tir, yani $\beta = \gamma$'dır. Dual olarak, her $\alpha_X$ bir epimorfizma ise $\beta \circ \alpha = \gamma \circ \alpha$ eşitliği $\beta_X \circ \alpha_X = \gamma_X \circ \alpha_X$ verir, yani $\beta_X = \gamma_X$ olur ve $\alpha$, $[\mathcal{C}, \mathcal{D}]$ içinde bir epimorfizmadır.
:::

::: solution exr:fnt-whiskering
1. $(K\alpha \circ \beta F)_X = K(\alpha_X) \circ \beta_{F(X)} = (\beta \ast \alpha)_X$. $\beta$'nın, $\mathcal{D}$'nin $\alpha_X \colon F(X) \to G(X)$ morfizması için doğallık karesi $K(\alpha_X) \circ \beta_{F(X)} = \beta_{G(X)} \circ H(\alpha_X)$ der ve bu $(\beta G \circ H\alpha)_X$'tir.
2. $K\alpha$, @chk:fnt-functor-categories gereğince doğaldır. $\beta F$ doğaldır, çünkü $f$ için karesi $\beta$'nın $F(f)$ için karesidir. Doğal dönüşümlerin dikey bileşkesi doğaldır, bu yüzden $\beta \ast \alpha$ doğaldır.
3. @thm:fnt-interchange içindeki gösterimi kullanın. Madde 1'den ve $K(\beta_X \circ \alpha_X) = K(\beta_X) \circ K(\alpha_X)$ olmasından, sol taraf $K\beta \circ K\alpha \circ \delta F \circ \gamma F$ olur. Yine madde 1'den, sağ taraf $(K\beta \circ \delta G) \circ (J\alpha \circ \gamma F)$'dir. $\delta$ ve $\alpha$ için madde 1 $K\alpha \circ \delta F = \delta G \circ J\alpha$ verir, çünkü ikisi de $\delta \ast \alpha$'dır. Böylece iki taraf eşit olur.
:::

::: solution exr:fnt-transpose-inverse
1. Satırları $(a, b)$ ve $(c, d)$ olan $A$ için $\det A = ad - bc$'dir. Bir $f$ halka homomorfizması $f(ad - bc) = f(a) f(d) - f(b) f(c) = \det f(A)$ verir.
2. $\sigma_R(A) = (A^{\mathsf T})^{-1}$ yazın. O zaman $\sigma_R(AB) = (B^{\mathsf T} A^{\mathsf T})^{-1} = (A^{\mathsf T})^{-1} (B^{\mathsf T})^{-1} = \sigma_R(A) \sigma_R(B)$'dir, yani $\sigma_R$ bir homomorfizmadır ve $\sigma_R \circ \sigma_R$ birim dönüşümdür, bu yüzden bir izomorfizmadır. Elemanlara uygulanan bir $f$ halka homomorfizması devrik almayla değişmelidir ve $f(A) f(A^{-1}) = f(A A^{-1}) = 1$ olduğundan ters almayla da değişmelidir. Yani $f(\sigma_R(A)) = \sigma_S(f(A))$'dır ve bu doğallıktır.
3. $A$'nın satırları $(1, 1)$ ve $(0, 1)$, $B$'nin satırları $(1, 0)$ ve $(1, 1)$ olsun; $n > 2$ ise birim matrisle tamamlayın. O zaman $AB$'nin satırları $(2, 1)$ ve $(1, 1)$, $BA$'nın satırları $(1, 1)$ ve $(1, 2)$'dir. $R$ içinde $1 \neq 0$ olduğu için $AB \neq BA$'dır ve ayrıca $A^{\mathsf T} B^{\mathsf T} = (BA)^{\mathsf T} \neq (AB)^{\mathsf T}$'dir. Yani $A \mapsto A^{\mathsf T}$ çarpımları korumaz.
:::

::: solution exr:fnt-identity-nats
1. Her $a \mapsto na$ dönüşümü değişmeli gruplar arasında bir homomorfizmadır ve her $f$ homomorfizması için $f(na) = n f(a)$'dır.
2. $n = \alpha_{\mathbb{Z}}(1)$ olsun. $a \in A$ için $h_a \colon \mathbb{Z} \to A$, $h_a(1) = a$ olan homomorfizma olsun. $h_a$ için doğallık $\alpha_A(a) = \alpha_A(h_a(1)) = h_a(\alpha_{\mathbb{Z}}(1)) = h_a(n) = na$ verir.
3. Aynı sav, $h_g \colon \mathbb{Z} \to G$, $1 \mapsto g$ ile, $\alpha_G(g) = g^n$ verir. $n \ge 2$ için $(ab)^n = ab\,ab \cdots ab$ ve $a^n b^n$, $a$ ile $b$ üzerindeki serbest grubun farklı indirgenmiş kelimeleridir. $n \le -1$ için $(ab)^n = (b^{-1} a^{-1})^{-n}$ indirgenmiş kelimesi $b^{-1}$ ile başlar ve $a^n b^n$, $a^{-1}$ ile başlar. Yani yalnızca $n = 0$ ve $n = 1$ her grup için bir homomorfizma verir ve ikisi de doğal dönüşüm verir. $S_3$ içinde her elemanın mertebesi $1$, $2$ ya da $3$'tür, bu yüzden $g^n$ yalnızca $n$'nin $6$ modülündeki değerine bağlıdır. Dönüşüm ancak ve ancak $6$ modülünde $n \equiv 0$ ya da $n \equiv 1$ ise $S_3$'ün bir homomorfizmasıdır. Örneğin $n = 2$ için, $st$'nin mertebesi $3$ olan iki $s$, $t$ transpozisyonu $(st)^2 \neq 1 = s^2 t^2$ verir.
:::

::: solution exr:fnt-character-dual
1. Bir $\varphi \colon A \to B$ homomorfizması $\widehat{\varphi} \colon \widehat{B} \to \widehat{A}$, $\chi \mapsto \chi \circ \varphi$ dönüşümünü verir. Bu, noktasal toplam için bir homomorfizmadır, $\widehat{1_A}$ birim dönüşümdür ve dual uzaydaki gibi $\widehat{\psi \circ \varphi} = \widehat{\varphi} \circ \widehat{\psi}$'dir. $\widehat{A}$ grubu sonludur: bir karakter, sonlu bir üreteç kümesi üzerindeki değerleriyle belirlenir ve her değer sonlu $\frac{1}{|A|}\mathbb{Z}/\mathbb{Z}$ grubunda yer alır.
2. $\kappa_A(a)(\chi) = \chi(a)$ yazın. Her $\kappa_A$ bir homomorfizmadır. $\varphi \colon A \to B$ için çift şapka $\Phi$'yi $\Phi \circ \widehat{\varphi}$'ye gönderir ve $\kappa_A(a) \circ \widehat{\varphi}$, $\chi$'yi $\chi(\varphi(a)) = \kappa_B(\varphi(a))(\chi)$'ye gönderir. Bu doğallıktır. $A = \mathbb{Z}/n$ için bir karakter $\chi(1)$ ile belirlenir ve bu, $\frac{1}{n}\mathbb{Z}/\mathbb{Z}$'nin herhangi bir elemanı olabilir, bu yüzden $\widehat{A} \cong \mathbb{Z}/n$'dir. A3, Bölüm 8 gereğince sonlu bir değişmeli grup devirli grupların çarpımıdır ve sonlu bir çarpımın şapkası şapkaların çarpımıdır. Yani $|\widehat{A}| = |A|$ ve $|\widehat{\widehat{A}}| = |A|$'dır. $a \neq 0$ ise, $a$'nın sıfırdan farklı koordinatı olan devirli bir çarpanın bir karakteri $\chi(a) \neq 0$ olan $\chi$'yi verir. Yani $\kappa_A$ birebirdir, dolayısıyla birebir örtendir.
3. Her $\varphi$ izomorfizması için $\widehat{\varphi} \circ \theta_B \circ \varphi = \theta_A$ olan $\theta_A \colon A \to \widehat{A}$ izomorfizmaları olsun. $A = B = \mathbb{Z}/5$ ve $\varphi(x) = 2x$ alın. O zaman $\widehat{\varphi}(\chi) = 2\chi$ olur ve $\theta_A(x) = 2\,\theta_A(2x) = 4\,\theta_A(x)$'tir. Yani $3\,\theta_A(x) = 0$'dır. $\widehat{\mathbb{Z}/5}$'in her elemanının mertebesi $1$ ya da $5$'tir, bu yüzden $\theta_A(x) = 0$ olur, bu bir çelişkidir.
:::

::: solution exr:fnt-center-category
1. Birim dönüşüm merkezdedir ve merkezin iki elemanının dikey bileşkesi de merkezdedir, bu yüzden merkez bir monoiddir. $\alpha$ ve $\beta$ merkezde olsun ve $1_{\mathcal{C}}$'nin birim dönüşümünü $1$ ile yazın. @def:fnt-horizontal içindeki bileşenler $\alpha \ast 1 = \alpha = 1 \ast \alpha$ verir. Şimdi @thm:fnt-interchange içindeki bütün funktörleri $1_{\mathcal{C}}$'ye eşit alın. O zaman $\alpha \circ \beta = (\alpha \circ 1) \ast (1 \circ \beta) = (\alpha \ast 1) \circ (1 \ast \beta) = \alpha \ast \beta$ olur ve aynı biçimde $\beta \circ \alpha = (1 \circ \alpha) \ast (\beta \circ 1) = (1 \ast \beta) \circ (\alpha \ast 1) = \alpha \ast \beta$'dır. Yani $\alpha \circ \beta = \beta \circ \alpha$'dır.
2. $\mathsf{B}G$'nin birim funktöründen kendisine bir doğal dönüşüm, @ex:fnt-horizontal gereğince, her $g \in G$ için $g c = c g$ olan bir $c$ elemanıdır. Bunlar $G$'nin merkezinin elemanlarıdır ve bileşke çarpımdır.
3. $r \in R$ için $r$ ile çarpma, $R$ değişmeli olduğu için her modülde $R$-doğrusaldır ve her $R$-doğrusal dönüşümle değişmelidir. Yani merkezdedir. Tersine, $\alpha$ merkezde olsun ve $r = \alpha_R(1)$ alın. $m \in M$ için $h_m \colon R \to M$, $s \mapsto sm$ dönüşümü $R$-doğrusaldır ve doğallık $\alpha_M(m) = h_m(\alpha_R(1)) = rm$ verir. Farklı $r$ değerleri $R$ üzerinde farklı dönüşümler verir. Yani merkez ile $R$ arasında birebir örten bir fonksiyon vardır.
:::
