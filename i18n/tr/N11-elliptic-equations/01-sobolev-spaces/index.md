---
title: "Sobolev uzayları"
source: content/N11-elliptic-equations/01-sobolev-spaces/index.md
source_hash: "65b2c5f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çubuk, $x = 0$'da birleştirilmiş iki metalden yapılmıştır. Sol yarının ısı iletkenliği sağ yarınınkinin iki katıdır. Denge durumunda her noktadan aynı ısı akar, dolayısıyla sıcaklığın sağdaki eğimi soldaki eğimin iki katıdır. Sıcaklığın grafiğinin birleşme yerinde bir köşesi vardır. Demek ki doğanın seçtiği fonksiyon $C^1$ sınıfından değildir ve onun bir türevinin olduğu bir fonksiyonlar uzayına ihtiyacımız vardır.

@fig:esb-opening aynı köşeyi bir limit olarak gösteriyor. Pürüzsüz fonksiyonlar gittikçe daha keskin bükülür ve enerjileri sınırlı kalır.

::: figure fig:esb-opening {fig=n11-esb-opening width=0.95}
(a) $k = 2, 4, 8$ için $(-1, 1)$ üzerinde $u_k(x) = \sqrt{x^2 + k^{-2}}$ fonksiyonları ve limitleri $|x|$. (b) Türevleri. (c) $k = 1, \dots, 16$ için $\int_{-1}^1 u_k'^2 \, dx$ enerjileri. Bunlar artarak $2$'ye gider; bu, $|x|$'in $\pm 1$ eğiminin karesinin integralidir.
:::

Bu bölüm Sobolev uzaylarını kurar. Bir fonksiyon, kendisi ve türevleri $L^p$'deyse böyle bir uzaya aittir; buradaki türevler kısmi integrasyonla tanımlanır. Uzaylar tamdır, dolayısıyla enerjisi sınırlı fonksiyonların limitleri vardır. Bedeli şudur: bir fonksiyon yalnızca sıfır ölçülü bir küme farkıyla bilinir ve bir bölgenin sınırı üzerindeki değerlerinin kendilerine ait bir tanıma ihtiyacı vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun bir zayıf türevi olup olmadığına karar vermek ve onu hesaplamak;
- $|x|$'in hangi kuvvetlerinin $W^{1,p}$'ye ait olduğuna karar vermek;
- bir Sobolev fonksiyonuna, bir kümenin içinde ve sınıra kadar, pürüzsüz fonksiyonlarla yaklaşmak;
- Sobolev fonksiyonlarını bir Lipschitz bölgesinden bütün uzaya genişletmek ve bir sivri noktanın buna neden izin vermediğini söylemek;
- bir Sobolev fonksiyonuna sınır değerleri vermek ve bunları kısmi integrasyonda kullanmak;
- çember üzerindeki hangi fonksiyonların, enerjisi sonlu fonksiyonların sınır değerleri olduğuna karar vermek.

## Ön koşullar

N6'dan: $L^p$ uzayları, yumuşatma (@prop:lsp-mollify) ve ötelemenin sürekliliği (@prop:lsp-translation). N7'den: test fonksiyonları ve distribüsyonların türevleri (@def:lcvx-derivative) ile refleksif uzaylar. N8'den, Kısım 1.3, 1.7 ve 1.9 için: Plancherel teoremi ve $H^s(\mathbb{R}^n)$ uzayları (@def:tdis-sobolev). N9'dan: enerji uzayı (@def:psv-energy), Rademacher teoremi (@prop:phj-rademacher) ve Dirichlet ilkesi.

$U$, $n \ge 1$ olmak üzere $\mathbb{R}^n$'nin boş olmayan açık bir alt kümesidir. $\bar V$ kompaktsa ve $U$'nun içindeyse $V \Subset U$ yazarız. $L^p(U)$'nun normu $\lVert \cdot \rVert_{L^p(U)}$, $p'$ ise eşlenik üstür: $\frac1p + \frac1{p'} = 1$. $B_r(x)$, merkezi $x$ ve yarıçapı $r$ olan açık yuvardır ve $B_r = B_r(0)$'dır. *Test fonksiyonları* $C_c^\infty(U)$'nun elemanlarıdır; $\rho_\varepsilon$ ise N7'nin, $B_\varepsilon$'un dışında $0$ olan yumuşatıcısıdır. Bir fonksiyon, $\bar U$'yu içeren bir açık küme üzerinde $C^k$ sınıfındansa *$\bar U$ üzerinde $C^k$ sınıfındandır*. Kompakt bir $K \subset U$ için bir *kesme fonksiyonu*, $0 \le \chi \le 1$ olan ve $K$'nin yakınında $\chi = 1$ olan bir $\chi \in C_c^\infty(U)$'dur. Fourier dönüşümünün kullanıldığı yerler dışında fonksiyonlar gerçek değerlidir.
