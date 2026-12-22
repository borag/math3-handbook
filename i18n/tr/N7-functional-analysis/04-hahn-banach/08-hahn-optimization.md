---
title: "Bağlantı: optimizasyonda ayırma"
source: content/N7-functional-analysis/04-hahn-banach/08-hahn-optimization.md
source_hash: "dedda4b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Optimizasyon cildi, ayırma teoremlerini $\mathbb{R}^n$ içinde ispatlar ve dışbükey programların dualitesini onların üzerine kurar. Bu kısım, o cildin ispatlarını bu bölümün ispatlarıyla karşılaştırır ve sonsuz boyutta nelerin değiştiğini gösterir. Sonraki bölümler bu kısma dayanmaz.

## $\mathbb{R}^n$ içinde ve normlu uzaylarda ayırma {#sec:hahn-link-c4 link=C4}

C4, Bölüm 1, bir $y$ noktasını $\mathbb{R}^n$ içindeki boş olmayan kapalı ve dışbükey bir $C$ kümesinden en yakın $x = P_C(y)$ noktasıyla ayırır (@thm:cvxs-separation). [[separating-hyperplane|Ayıran hiperdüzlemin]] normali $y - x$'tir. Bu, $\mathbb{R}^n$ içinde @cor:hahn-closed-convex sonucudur ve @alg:hahn-separate aynı düşünceyi kullanır. Bir Hilbert uzayında Bölüm 2'deki en yakın nokta aynı ispatı verir. @ex:bsp-no-nearest örneğinin $c_0$ içinde gösterdiği gibi, genel bir normlu uzayda en yakın noktalar bulunmak zorunda değildir ve onların yerini Minkowski fonksiyoneli alır.

C4 ayrıca $\mathbb{R}^n$ içinde boş olmayan, ayrık ve dışbükey herhangi iki kümeyi, açıklık ya da kapalılık koşulu olmadan, kesin olmayan biçimde ayırır (@prop:cvxs-disjoint-separation). Sonsuz boyutta bu bozulur. $\ell^2$'nin yoğun $c_{00}$ alt uzayı ile onun dışındaki bir nokta ayrık ve dışbükeydir, ama hiçbir kapalı hiperdüzlem onları ayırmaz (@ex:hahn-dense-subspace). $\mathbb{R}^n$ içinde boş olmayan dışbükey bir kümenin, afin germesine göre iç noktaları vardır ve C4 bunları kullanır. Sonsuz boyutta, @thm:hahn-separation-open teoremindeki gibi, kümenin kendisinde bir iç nokta gerekir.

C4'ün [[supporting-hyperplane|destek hiperdüzlemi]] teoreminin (@thm:cvxs-supporting), bir normlu uzayda, bir iç noktası olan dışbükey bir $C$ kümesi için aynı biçimi vardır. $x_0$, $C$'nin bir sınır noktası ise @thm:hahn-separation-open teoremini $C$'nin içine ve $\{ x_0 \}$ kümesine uygulayın. Dışbükey bir kümenin içi dışbükeydir ve $f = f(x_0)$ kapalı hiperdüzlemi $C$'yi $x_0$ noktasında destekler. @thm:hahn-norming teoreminin normlayan fonksiyonelleri, bir yuvarın destek hiperdüzlemleridir.

C4, Farkas lemmasını (@thm:cvxs-farkas), $b$'yi $\{ A x : x \ge 0 \}$ konisinden ayırarak ispatlar. Bu koni kapalıdır (@prop:cvxs-cone-closed) ve ispat buna dayanır. Demek ki Farkas lemması, $\mathbb{R}^m$ içindeki kapalı dışbükey $\{ A x : x \ge 0 \}$ konisine ve $b$ noktasına uygulanan @cor:hahn-closed-convex sonucudur. Sonsuz boyutta kapalı bir koninin sınırlı bir operatör altındaki görüntüsü kapalı olmak zorunda değildir ve lemma bozulabilir. $\ell^2$ üzerinde $T x = (x_k/k)_k$ ve $b = (1/k)_k$ olsun. $x \ge 0$ koşullu $T x = b$ denklemi $x = \mathbf{1}$ gerektirir, ama bu $\ell^2$ içinde değildir. Öteki sistem, $T^* y = (y_k/k)_k \ge 0$ ve $\langle b, y \rangle < 0$ olan bir $y$ ister. Ama $T^* y \ge 0$, $y \ge 0$ olmasını zorunlu kılar ve o zaman $\langle b, y \rangle = \sum_k y_k/k \ge 0$ olur. Demek ki iki sistemin de çözümü yoktur.

Doğrusal programlamanın dualite teoremi (@thm:lpsx-duality) Farkas lemmasına dayanır. Dışbükey programlar için güçlü dualite teoremi (@thm:ldual-strong-duality) [[slater-condition|Slater koşulunu]] varsayar: olurlu bir noktada her $i$ için $g_i < 0$ olur. İspatta bu nokta, iki dışbükey kümeden birine bir iç nokta verir, böylece ayırma aşikâr olmaz. $L^2$ içindeki optimal kontrol problemleri gibi sonsuz boyutlu programlar, C4'ün ayırması yerine @thm:hahn-separation-open ile aynı akıl yürütmeyi kullanır. [[fenchel-duality|Fenchel dualitesi]] (@thm:ldual-fenchel), iki fonksiyondan biri, ötekinin sonlu olduğu bir noktada sürekli iken, aynı biçimde taşınır. C17 Dışbükey Analiz bu bölümün üzerine kurulur: sonsuz boyutta ayırmadan başlar ve dışbükey eşlenikleri, alt diferansiyelleri ve Fenchel dualitesini geliştirir.

::: check chk:hahn-link-c4
1. $A$ bir $m \times n$ matris ve $b \notin \{ A x : x \ge 0 \}$ olsun. @cor:hahn-closed-convex sonucunu kullanarak $A^T y \ge 0$ ve $\langle b, y \rangle < 0$ olan bir $y \in \mathbb{R}^m$ bulun.
2. $\ell^2$ üzerindeki $T x = (x_k/k)_k$ operatörü için $T$'nin görüntü kümesinin $\ell^2$ içinde yoğun olduğunu, ama kapalı olmadığını gösterin.
3. $\mathbb{R}^n$ içinde ayrık iki dışbükey kümenin ayrılması, bunlardan birinde bir iç nokta gerektirir mi?
:::
