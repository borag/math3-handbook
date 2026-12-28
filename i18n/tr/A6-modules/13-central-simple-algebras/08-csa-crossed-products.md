---
title: Çaprazlanmış çarpımlar
source: content/A6-modules/13-central-simple-algebras/08-csa-crossed-products.md
source_hash: "4cd796c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Çaprazlanmış çarpımlar {#sec:csa-link-a5 link=A5}

Bu isteğe bağlı kısım Galois teorisine bağlanır. A5, sonlu bir [[galois-extension|Galois genişlemesi]] olan $L/k$ genişlemesini [[galois-group|Galois grubu]] $G$ üzerinden inceler. Böyle bir genişleme, $L$'yi maksimal alt cisim olarak içeren merkezî basit cebirler kurar. Brauer, Hasse ve Noether'in ve Albert'in bir teoremi gereğince $\mathbb{Q}$'nun sonlu bir genişlemesi üzerindeki her merkezî bölme cebiri bir devirli cebirdir, özel olarak bir çaprazlanmış çarpımdır [@brauerhassenoether1932]. Bu kısım olguları verir. A10, aşağıdaki çaprazlanmış çarpımlar ve $\operatorname{Br}(L/k)$ üzerine olguları Galois kohomolojisiyle ispatlar. Devirli cebirler üzerine teorem sayı teorisi gerektirir ve A10 onu ispatlamaz.

**Çaprazlanmış çarpımlar.** $L/k$, grubu $G$ olan $n$ dereceli bir Galois genişlemesi olsun. $c : G \times G \to L^\times$ fonksiyonu şu koşulu sağlasın:
$$ c(\sigma, \tau)\, c(\sigma\tau, \rho) = \sigma\bigl(c(\tau, \rho)\bigr)\, c(\sigma, \tau\rho) \quad \text{şu elemanların her biri için: } \sigma, \tau, \rho \in G . $$ {#eq:csa-cocycle}
$(L, G, c)$ çaprazlanmış çarpımı, her $\sigma \in G$ için bir $u_\sigma$ elemanından oluşan bir tabanı olan, $L$ üzerindeki vektör uzayıdır; çarpımı şöyle verilir:
$$ u_\sigma\, x = \sigma(x)\, u_\sigma \quad (x \in L), \qquad u_\sigma u_\tau = c(\sigma, \tau)\, u_{\sigma\tau} . $$
@eq:csa-cocycle koşulu $(u_\sigma u_\tau) u_\rho = u_\sigma (u_\tau u_\rho)$ olduğunu söyler. $(L, G, c)$ cebiri $k$ üzerinde $n$ dereceli merkezî basit bir cebirdir ve $L$ bir maksimal alt cisimdir. $b_\sigma \in L^\times$ olmak üzere $b_\sigma u_\sigma$ yeni tabanı aynı cebiri verir ve $c$'yi değiştirir. Bu değişim farkıyla $c$ fonksiyonları $H^2(G, L^\times)$ kohomoloji grubunu oluşturur. $\operatorname{Br}(k)$ içinde $L$'nin parçaladığı sınıflar, $\operatorname{Br}(L/k)$ alt grubunu oluşturur ve $[(L, G, c)] \leftrightarrow [c]$ bir $\operatorname{Br}(L/k) \cong H^2(G, L^\times)$ izomorfizmasıdır.

**Devirli cebirler.** $G$, üreteci $\sigma$ olan ve mertebesi $n$ olan devirli bir grup olsun ve bir $b \in k^\times$ alın. $(L/k, \sigma, b)$ devirli cebirinin $L$ üzerinde $1, u, \dots, u^{n-1}$ tabanı vardır ve bu cebir $x \in L$ için $ux = \sigma(x)u$ ile $u^n = b$ eşitliklerini sağlar. Sınıfı ancak ve ancak $b$, bir $\gamma \in L^\times$ için [[field-norm|cisim normu]] $N_{L/k}(\gamma)$ ise $1$'dir; ayrıca şu izomorfizma vardır:
$$ \operatorname{Br}(L/k) \cong k^\times / N_{L/k}(L^\times) . $$

**Kuaterniyon cebirleri devirlidir.** $a \in k$ sıfırdan farklı ve kare olmayan bir eleman olsun. $(a, b)_k$ içinde $L = k + ki \cong k(\sqrt a)$ alın ve $\sigma(\sqrt a) = -\sqrt a$ olsun. O zaman $ji = \sigma(i)j$ ve $j^2 = b$ olur, dolayısıyla $u = j$ ile $(a, b)_k = (L/k, \sigma, b)$ olur. $L$ içinde $\alpha = x_0 + x_1 i$ ve $\beta = x_2 + x_3 i$ olmak üzere $x = \alpha + \beta j$ yazın. $N_{L/k}(x_0 + x_1\sqrt a) = x_0^2 - ax_1^2$ olduğundan @eq:csa-norm şu biçimi alır:
$$ N(x) = N_{L/k}(\alpha) - b\, N_{L/k}(\beta) . $$
$x \neq 0$ iken $N(x) = 0$ ise $\beta \neq 0$ olur ve $b = N_{L/k}(\alpha/\beta)$ bulunur. Tersine, $b = N_{L/k}(\gamma)$ ise $\gamma + j$ elemanının normu $0$'dır. Böylece @prop:csa-quaternion-simple gereğince, ancak ve ancak $b$, $k(\sqrt a)$'dan gelen bir norm ise $(a, b)_k \cong M_2(k)$ olur. $\mathbb{Q}(\sqrt{-1})/\mathbb{Q}$ için $-1$ bir norm değildir, çünkü $x^2 + y^2 = -1$ denkleminin rasyonel çözümü yoktur. Dolayısıyla @ex:csa-hamilton örneğinin gösterdiği gibi $(-1, -1)_{\mathbb{Q}}$ bir bölme halkasıdır.
