---
title: Denklikler
source: content/F6-category-theory/03-equivalences/03-eqv-equivalence.md
source_hash: "deaba361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kategorilerin izomorfizması $G \circ F = 1$ ve $F \circ G = 1$ eşitliklerini ister. Denklik ise bu eşitlikleri yalnızca doğal izomorfizma farkıyla ister.

## Tanım

::: definition def:eqv-equivalence (Kategorilerin denkliği)
$\mathcal{C}$ kategorisinden $\mathcal{D}$ kategorisine bir **kategorilerin denkliği** (equivalence of categories), bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü ile bir $G \colon \mathcal{D} \to \mathcal{C}$ funktöründen ve şu doğal izomorfizmalardan oluşur:
$$ \eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F , \qquad \varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}} . $$
O zaman $G$, $F$'nin ters denkliğidir. Böyle veriler varsa $\mathcal{C}$ ve $\mathcal{D}$ kategorileri denk kategorilerdir (equivalent categories) ve $\mathcal{C} \simeq \mathcal{D}$ yazarız.
:::

::: lean def:eqv-equivalence
:::

Yani $\mathcal{C}$'nin her $X$ nesnesi için bir $\eta_X \colon X \to G(F(X))$ izomorfizması vardır ve her $f \colon X \to X'$ morfizması için $G(F(f)) \circ \eta_X = \eta_{X'} \circ f$ karesi değişmelidir. Aynı biçimde, $\mathcal{D}$'nin her $Y$ nesnesi için $\varepsilon_Y \colon F(G(Y)) \to Y$ bir izomorfizmadır ve $Y$'ye göre doğaldır. Kategorilerin izomorfizması, $\eta$ ve $\varepsilon$'un birim olduğu bir denkliktir.

İlk örneği grupoitler verir. $n \ge 0$ için $\mathcal{B}_n$, nesneleri $n$ elemanlı kümeler ve morfizmaları birebir örten fonksiyonlar olan kategori olsun. Bu bir grupoittir (@ex:cat-groupoids). $[n] = \{1, \dots, n\}$ olsun ve $\mathsf{B}S_n$, simetrik grubun tek $\ast$ nesneli kategorisi olsun. @fig:eqv-equivalence $n = 2$ durumunu gösteriyor.

::: example ex:eqv-bijections ($n$ elemanlı kümeler ve simetrik grup)
$\mathcal{B}_n$ ve $\mathsf{B}S_n$ kategorileri denktir. $F \colon \mathsf{B}S_n \to \mathcal{B}_n$ funktörü $\ast$'ı $[n]$'ye, bir $\sigma$ permütasyonunu da kendisine göndersin. Öbür yön için $n$ elemanlı her $X$ kümesine, $\varphi_{[n]} = 1_{[n]}$ olacak biçimde, $X$'in bir numaralandırması olan bir $\varphi_X \colon X \to [n]$ birebir örten fonksiyonu seçin. $G(X) = \ast$ ve $f \colon X \to Y$ için $G(f) = \varphi_Y \circ f \circ \varphi_X^{-1}$ olsun. O zaman $G$ birimleri ve bileşkeleri korur, çünkü ortadaki $\varphi_Y^{-1} \circ \varphi_Y$ çarpanları sadeleşir.

Burada $G \circ F = 1$ olur, çünkü $\varphi_{[n]}$ birim fonksiyondur, yani $\eta$ birimdir. Sonra $F(G(X)) = [n]$ olur. $\varepsilon_X = \varphi_X^{-1} \colon [n] \to X$ olsun. $f \colon X \to Y$ için şu eşitlik geçerlidir:
$$ \varepsilon_Y \circ F(G(f)) = \varphi_Y^{-1} \circ \varphi_Y \circ f \circ \varphi_X^{-1} = f \circ \varepsilon_X , $$
dolayısıyla $\varepsilon$ doğaldır ve her bileşeni birebir örtendir.
:::

::: figure fig:eqv-equivalence {fig=f6-eqv-equivalence width=0.85}
$\mathsf{B}S_2$ ile iki elemanlı kümelerin denkliği, $\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$ kümeleri üzerinde. Solda: $s$ yer değiştirmesiyle tek $\ast$ nesnesi. Sağda: üç küme ve aralarındaki bazı birebir örten fonksiyonlar. Kesikli ok, $s$'yi $\{1, 2\}$'nin $F(s)$ yer değiştirmesine gönderen $F$'dir. Gri oklar $\varepsilon_X$ bileşenleridir. Program, üç küme arasındaki $18$ birebir örten fonksiyonun hepsini kurar, $G$'nin bir funktör olduğunu ve $\varepsilon$'un her doğallık karesinin değişmeli olduğunu kontrol eder.
:::

$n \ge 1$ olduğunda $F$ kategorilerin izomorfizması değildir, çünkü $\mathcal{B}_n$'nin çok sayıda nesnesi vardır. Aynı ispat, bütün nesneleri izomorf olan boş olmayan bir grupoidin, nesnelerinden birinin otomorfizma grubuyla denklik farkıyla belirlendiğini gösterir (@exr:eqv-groupoid-connected).

## Matrisler ve uzaylar

::: theorem thm:eqv-mat-vect (Matrisler ve uzaylar denktir)
$n$'yi $K^n$'ye ve $A$'yı $x \mapsto Ax$'e gönderen $M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$ funktörü bir kategorilerin denkliğidir. Dolayısıyla $\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$ olur.
:::

::: proof
Sonlu boyutlu her $V$ uzayının sıralı bir $b^V = (b_1, \dots, b_n)$ tabanını seçin; her $K^n$ için standart tabanı alın. $G(V) = \dim V$ olsun. Bir $T \colon V \to W$ doğrusal dönüşümü için $G(T)$, $T$'nin seçilen tabanlardaki matrisi olsun: $j$ numaralı sütunu, $T(b^V_j)$'nin $b^W$ tabanındaki koordinatlarını taşır. Bir bileşkenin matrisi matrislerin çarpımıdır ve $1_V$'nin matrisi birim matristir (A1, @thm:composition-matrix; ispatı her cisim üzerinde her taban için çalışır). Dolayısıyla $G$ bir funktördür.

$K^n$ uzaylarının tabanları standart olanlardır, bu yüzden $G(M(A)) = A$ ve $G \circ M = 1$ olur. Sonra $M(G(V)) = K^n$ olur, burada $n = \dim V$. $\varepsilon_V \colon K^n \to V$, bir izomorfizma olan $x \mapsto x_1 b^V_1 + \dots + x_n b^V_n$ dönüşümü olsun. Matrisi $A = G(T)$ olan bir $T \colon V \to W$ için hem $\varepsilon_W \circ M(A)$ hem de $T \circ \varepsilon_V$ dönüşümleri $e_j$ standart vektörünü $T(b^V_j) = \sum_i A_{ij} b^W_i$ vektörüne gönderir. Bu yüzden eşittirler, $\varepsilon$ doğaldır ve $M \circ G \Rightarrow 1$ doğal izomorfizmasıdır.
:::

::: lean thm:eqv-mat-vect
:::

İspat, sonlu boyutlu bütün uzayların tabanını aynı anda seçer. Bu uzaylar bir öz sınıf oluşturur, dolayısıyla bu, ZFC'nin sağlamadığı, bir sınıf üzerinde yapılan bir seçimdir. Kategoriler üzerine yazılan çoğu kitabın yaptığı gibi bu kitap da buna izin verir. Bir yol, global seçim aksiyomudur. Bir başka yol, sınıfın küme olduğu ve olağan seçim aksiyomunun geçerli olduğu bir $U$ evreninde çalışmaktır (@sec:cat-size). Uygulamada seçim bilinen seçimdir: bir doğrusal dönüşümle hesap yapmak için tabanlar seçin ve matrisle çalışın.

## Ön sıralamalar ve kısmi sıralı kümeler

Bir $P$ ön sıralaması, $x$'ten $y$'ye en çok bir morfizma bulunan bir kategoridir (@ex:cat-preorder-category). $x \le y$ ve $y \le x$ olduğunda iki eleman izomorftur (@prop:cat-poset-iso). Bunun için $x \sim y$ yazın. Bu bir denklik bağıntısıdır ve sıralama $P/{\sim}$ bölüm kümesine geçer: $x \le y$ olduğunda $[x] \le [y]$ olsun. Bu iyi tanımlıdır, çünkü $x' \sim x$ ve $y \sim y'$ için $x' \le x \le y \le y'$ olur. Bu bir kısmi sıralamadır, çünkü $[x] \le [y] \le [x]$ ise $x \sim y$ olur. @fig:eqv-preorder bir örnek gösteriyor.

::: example ex:eqv-preorder (Bir ön sıralama bir kısmi sıralı kümeye denktir)
$F \colon P \to P/{\sim}$, $x \mapsto [x]$ bölüm dönüşümü olsun. Monotondur, dolayısıyla bir funktördür. Her $c$ sınıfında bir temsilci $r(c)$ seçin ve $G \colon P/{\sim} \to P$, $c \mapsto r(c)$ olsun. $G$ monotondur, çünkü $[x] \le [y]$ ise $r[x] \sim x \le y \sim r[y]$ olur. O zaman $F \circ G$, $P/{\sim}$'nin birim funktörüdür. Ayrıca $G(F(x)) = r[x] \sim x$ olduğundan bir $\eta_x \colon x \to r[x]$ izomorfizması vardır. Bir ön sıralamada bütün kareler değişmelidir, çünkü her hom-kümesinin en çok bir elemanı vardır. Dolayısıyla $\eta$ doğaldır ve $P \simeq P/{\sim}$ olur.
:::

::: figure fig:eqv-preorder {fig=f6-eqv-preorder width=0.8}
$\{-2, -1, 0, 1, 2\}$ üzerinde, $|x| \le |y|$ olduğunda $x \le y$ olan ön sıralama. Solda: izomorf elemanların sınıfları $\{0\}$, $\{-1, 1\}$ ve $\{-2, 2\}$; bir sınıfın içinde iki yönde oklar var. Sağda: sınıfların kısmi sıralı kümesi, $0 < 1 < 2$ zinciri. Program, bağıntının bir ön sıralama olduğunu kontrol eder, sınıfları hesaplar ve sınıfların sıralamasının iyi tanımlı olduğunu ve bir zincir olduğunu kontrol eder.
:::

## Denklik bir denklik bağıntısıdır

::: proposition prop:eqv-inverse (Ters denklikler)
$(F, G, \eta, \varepsilon)$, $\mathcal{C}$'den $\mathcal{D}$'ye bir denklikse $(G, F, \varepsilon^{-1}, \eta^{-1})$, $\mathcal{D}$'den $\mathcal{C}$'ye bir denkliktir. Her birim funktör bir denkliktir.
:::

::: proof
Bir doğal izomorfizmanın tersi doğaldır (@thm:fnt-componentwise-iso). Dolayısıyla $\varepsilon^{-1} \colon 1_{\mathcal{D}} \Rightarrow F \circ G$ ve $\eta^{-1} \colon G \circ F \Rightarrow 1_{\mathcal{C}}$ doğal izomorfizmalardır; tanımın $F$ ile $G$'nin rolleri yer değiştirmiş olarak istediği de budur. Birim funktör için $G = 1$ alın ve $\eta$ ile $\varepsilon$ için birimleri kullanın.
:::

::: lean prop:eqv-inverse
:::

::: proposition prop:eqv-compose (Denkliklerin bileşkesi)
$(F, G, \eta, \varepsilon)$, $\mathcal{C}$'den $\mathcal{D}$'ye bir denklik ve $(F', G', \eta', \varepsilon')$, $\mathcal{D}$'den $\mathcal{E}$'ye bir denklik olsun. O zaman $F' \circ F$, $\mathcal{C}$'den $\mathcal{E}$'ye bir denkliktir ve ters denkliği $G \circ G'$'dür.
:::

::: proof
$\mathcal{C}$'deki $X$ için $\theta_X = G(\eta'_{F(X)}) \circ \eta_X \colon X \to G G' F' F (X)$ olsun. Bu, izomorfizmaların bileşkesidir, çünkü $G$ izomorfizmaları korur (@prop:fnt-preserves-iso). $f \colon X \to Y$ için, $\eta'$'nün $F(f)$'deki ve $\eta$'nın $f$'deki doğallığı şu eşitliği verir:
$$ G G' F' F(f) \circ G(\eta'_{F(X)}) \circ \eta_X = G(\eta'_{F(Y)}) \circ G F(f) \circ \eta_X = G(\eta'_{F(Y)}) \circ \eta_Y \circ f . $$
Demek ki $\theta$, $1_{\mathcal{C}} \Rightarrow (G \circ G') \circ (F' \circ F)$ doğal izomorfizmasıdır. Aynı biçimde $\varepsilon'_Z \circ F'(\varepsilon_{G'(Z)})$, $(F' \circ F) \circ (G \circ G') \Rightarrow 1_{\mathcal{E}}$ doğal izomorfizmasıdır.
:::

::: lean prop:eqv-compose
:::

Böylece $\simeq$ yansımalı, simetrik ve geçişkendir. Önerme ayrıca şunu söyler: $\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$ denkliği ve bir ön sıralamanın sınıflarının kısmi sıralı kümesine denkliği, başka her denklikle birleştirilebilir.

::: check chk:eqv-equivalence
1. @ex:eqv-preorder içinde $P$, $|x| \le |y|$ olduğunda $x \le y$ olan tam sayılar olsun. $P/{\sim}$ nedir? $G$'nin $5$'in sınıfındaki iki olası seçimi nedir?
2. @thm:eqv-mat-vect ispatında $V$, $\mathbb{R}$ üzerinde dereceleri $2$'den küçük polinomlar olsun, tabanı $(1, t)$ olsun ve $T$, $V \to V$ türevi olsun. $G(T)$ nedir?
3. Bir grupoide denk olan bir kategorinin grupoit olduğunu gösterin.
:::
