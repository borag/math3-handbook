---
title: "Uçlar ve kouçlar"
source: content/F6-category-theory/11-kan-extensions/06-kan-coends.md
source_hash: "6796d95b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım kouçları ve uçları, yani iki değişkenli bir funktörün köşegeni boyunca kolimitlerini ve limitlerini tanımlar. Bunlar noktasal formülü, doğal dönüşümleri ve modüllerin tensör çarpımlarını tek bir gösterimle yazar.

## Kokamalar ve kouçlar

$H \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ bir funktör olsun. $f \colon c \to c'$ için, $H$'nin $(f, 1_c)$ ve $(1_{c'}, f)$ üzerindeki değerlerini $H(f, c) \colon H(c', c) \to H(c, c)$ ve $H(c', f) \colon H(c', c) \to H(c', c')$ ile gösterin.

::: definition def:kan-coend (Kouç ve uç)
$H$'nin bir *kokaması*, şu koşulu sağlayan $w_c \colon H(c, c) \to e$ morfizmalarından oluşan bir aile ile birlikte bir $e$ nesnesidir:
$$ w_c \circ H(f, c) = w_{c'} \circ H(c', f) \quad \text{şu morfizmaların her biri için: } f \colon c \to c' . $$ {#eq:kan-cowedge}
$H$'nin evrensel bir $(\int^{c} H(c, c), w)$ kokamasına **kouç** (coend) denir: her $(e, v)$ kokaması için, öyle tek bir $u \colon \int^{c} H(c, c) \to e$ vardır ki bütün $c$'ler için $u \circ w_c = v_c$ olur. Dual olarak, bir *kama*, $H(c, f) \circ w_c = H(f, c') \circ w_{c'}$ olan bir $w_c \colon e \to H(c, c)$ ailesidir ve bir *uç* $\int_{c} H(c, c)$ evrensel bir kamadır.
:::

::: lean def:kan-coend
:::

$\mathcal{C}$ küçük ve $\mathcal{E} = \mathsf{Set}$ olduğunda kouç, kuralın ürettiği denklik bağıntısı farkıyla şu kümedir:
$$ \int^{c} H(c, c) = \Big( \coprod_c H(c, c) \Big) \Big/ \big( H(f, c)(x) \sim H(c', f)(x) \text{ şunlar için: } f \colon c \to c' \text{ ve } x \in H(c', c) \big) , $$
ve bu küme, @def:lim-equalizer tanımındaki gibi, iki tane $\coprod_{f} H(c', c) \to \coprod_c H(c, c)$ fonksiyonunun koeşitleyicisidir. Uç, her $f \colon c \to c'$ için $H(c, f)(x_c) = H(f, c')(x_{c'})$ olan $(x_c) \in \prod_c H(c, c)$ ailelerinin kümesidir. @fig:kan-coend içindeki resim @eq:kan-cowedge koşulunu çizer ve bir kouç ile bir uç hesaplar.

::: figure fig:kan-coend {fig=f6-kan-coend width=0.95}
Kokama koşulu ve $\mathsf{B}S_3$'ün hom-funktörünün koucu. Solda: $H \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$'nin bir kokaması, her $f \colon c \to c'$ için $w_c \circ H(f, c) = w_{c'} \circ H(c', f)$ olan bir $w_c \colon H(c, c) \to e$ ailesidir. Kouç, evrensel kokamadır. Sağda: $\mathcal{C} = \mathsf{B}S_3$ ve $H$ hom-funktörü için $H(\ast, \ast) = S_3$'tür ve $f$, $x \mapsto x f$ ve $x \mapsto f x$ ile etki eder. Kouç, $x f \sim f x$ farkıyla $S_3$'tür, yani eşlenik sınıflarının kümesidir: $1$, $2$ ve $3$ elemanlı $3$ sınıf. Program sınıfları ve ucu, yani bütün $f$'ler için $f a = a f$ olan $a$ elemanlarının kümesini hesaplar. $S_3$'ün merkezi $\{1\}$ olduğundan ucun $1$ elemanı vardır.
:::

Üç örnek aşağıdadır.

1. *Eşlenik sınıfları.* Bir $G$ grubu ve $\mathsf{B}G$'nin hom-funktörü için $x f \sim f x$ kuralı, $y = x f$ ile $y \sim f y f^{-1}$'dir. Demek ki kouç, $G$'nin eşlenik sınıflarının kümesidir (@def:act-conjugacy-class) ve uç, merkezdir (@def:hom-center).
2. *Dengeli çarpımlar.* $A$ bir sağ, $X$ bir sol $H$-kümesi olsun ve $H$, $A \times X$ üzerinde birinci değişkende $A$ yoluyla, ikinci değişkende $X$ yoluyla etki etsin. $\mathsf{B}H$ üzerindeki kouç, $(a h, x) \sim (a, h \cdot x)$ farkıyla ikililerin $A \times_H X$ kümesidir. $A = G$ için bu, @eq:kan-induced ile verilen indüklenmiş $G$-kümesidir.
3. *Doğal dönüşümler.* Sıradaki önerme $\operatorname{Nat}(F, G)$'yi bir uç olarak yazar. $\mathsf{B}G$'nin birim funktörü için yine merkezi verir.

::: proposition prop:kan-end-nat (Uç olarak doğal dönüşümler)
$\mathcal{C}$ küçük, $\mathcal{D}$ yerel olarak küçük, $F, G \colon \mathcal{C} \to \mathcal{D}$ de funktörler olsun. O zaman
$$ \operatorname{Nat}(F, G) = \int_{c} \mathcal{D}(F(c), G(c)) , $$ {#eq:kan-end-nat}
yani $\mathcal{C}^{\mathrm{op}} \times \mathcal{C}$ üzerindeki $(c', c) \mapsto \mathcal{D}(F(c'), G(c))$ funktörünün ucudur.
:::

::: proof
Ucun bir elemanı bir $\alpha_c \in \mathcal{D}(F(c), G(c))$ ailesidir. $f \colon c \to c'$ için $H(c, f)$ fonksiyonu $\alpha_c$'yi $G(f) \circ \alpha_c$'ye, $H(f, c')$ de $\alpha_{c'}$'yü $\alpha_{c'} \circ F(f)$'ye gönderir. Demek ki aile üzerindeki koşul $G(f) \circ \alpha_c = \alpha_{c'} \circ F(f)$'dir; bu, $\alpha$'nın doğallığıdır.
:::

::: lean prop:kan-end-nat
:::

## Kouç olarak noktasal formül

::: proposition prop:kan-coend-formula (Kouç olarak noktasal formül) {lean="none: Mathlib has the coend as a colimit but no computation of it for sets and no link to the pointwise left Kan extension, and comparing the two colimits is long"}
$\mathcal{C}$ küçük ve $\mathcal{D}$ yerel olarak küçük olmak üzere $K \colon \mathcal{C} \to \mathcal{D}$ ve $F \colon \mathcal{C} \to \mathsf{Set}$ funktörler olsun. O zaman
$$ (\operatorname{Lan}_K F)(d) \cong \int^{c} \mathcal{D}(K(c), d) \times F(c) . $$ {#eq:kan-coend-formula}
:::

::: proof
$H(c', c) = \mathcal{D}(K(c'), d) \times F(c)$ alın. $f \colon c \to c'$ için $H(f, c)$ fonksiyonu $(a, x)$'i $(a \circ K(f), x)$'e, $H(c', f)$ de $(a, x)$'i $(a, F(f)(x))$'e gönderir. Demek ki kouç, $(a \circ K(f), x) \sim (a, F(f)(x))$ farkıyla $(a, x)$ ikililerinin kümesidir. Bu, $f \colon (c, a \circ K(f)) \to (c', a)$ ile, @sec:kan-pointwise kısmının $F \circ P_d$'nin kolimiti için verdiği bağıntıdır, dolayısıyla @eq:kan-pointwise iddiayı verir.
:::

Kotam bir $\mathcal{E}$ ve $F \colon \mathcal{C} \to \mathcal{E}$ için $\mathcal{D}(K(c), d) \times F(c)$ çarpımının yerini, her $K(c) \to d$ morfizması için bir tane olmak üzere $F(c)$'nin kopyalarının koçarpımı alır ve formül aynı biçimde geçerlidir.

## Kouç olarak modüllerin tensör çarpımı {#sec:kan-link-a6 link=A6}

Bu kısım bu bölümü A6'ya bağlar ve kitabın geri kalanı ona dayanmaz. Bir $R$ halkası, hom-kümesi $R$ değişmeli bir grup, bileşkesi de çarpma olan tek nesneli bir kategoridir. Bir $M$ sağ $R$-modülü, $R^{\mathrm{op}}$ üzerinde morfizmalarda toplamsal olan bir funktördür ve bir $N$ sol modülü, $R$ üzerinde böyle bir funktördür. Kümelerin çarpımının yerine değişmeli grupların tensör çarpımını koyun ve $(\ast, \ast) \mapsto M \otimes_{\mathbb{Z}} N$ funktörünü oluşturun. O zaman değişmeli bir $e$ grubuna giden bir kokama, bütün $r$'ler için $w(m r \otimes n) = w(m \otimes r n)$ olan bir $w \colon M \otimes_{\mathbb{Z}} N \to e$ homomorfizmasıdır. Bunlar @def:tnsm-balanced-map tanımındaki dengeli $M \times N \to e$ dönüşümleridir. Demek ki bu funktörün koucu evrensel dengeli dönüşümdür; bu da @thm:tnsm-universal gereğince, @def:tnsm-tensor-product tanımındaki $M \otimes_R N$ [[tensor-product-modules|modüllerin tensör çarpımıdır]]. @sec:tnsm-construction kısmındaki inşa, bu kouç için koeşitleyici formülüdür.

::: check chk:kan-coends
1. $\mathsf{B}(\mathbb{Z}/3)$'ün hom-funktörünün koucunu ve ucunu hesaplayın.
2. $\mathsf{2}$ kısmi sıralı kümesinin hom-funktörünün koucunu ve ucunu hesaplayın.
3. $A$ bir sağ $H$-kümesi olsun. $H$ kendi üzerinde soldan etki etmek üzere $A \times_H H \cong A$ olduğunu gösterin.
:::
