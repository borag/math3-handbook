---
title: "Özet"
source: content/N12-spectral-theory/05-stone-theorem/summary.md
source_hash: "91d70eac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Serbest ısı ve Schrödinger evrimleri, $H = -\Delta$'nın $e^{-tH}$ ve $e^{-itH}$ fonksiyonlarıdır (@eq:ston-free-groups, @ex:ston-free-gaussian).
- $f(A)$, ancak ve ancak $\lVert f \rVert_{E, \infty} < \infty$ ise sınırlıdır, gerçek $f$ için $g(f(A)) = (g \circ f)(A)$'dır ve baskılanan noktasal limitler güçlü limitler verir (@prop:ston-calculus-rules). $f(A)$'nın spektrumu $f$'nin $E$-esas görüntüsüdür (@prop:ston-spectral-mapping).
- $A \ge 0$ için $(1 + \frac tn A)^{-n}$, yani $n$ kapalı Euler adımı, normda, $t$'ye ve $A$'ya göre düzgün olarak $e^{-tA}$'ya yakınsar (@prop:ston-euler). Bir $m(-\Delta)$ çarpanı, ancak ve ancak $m$, Lebesgue ölçüsü sıfır olan bir kümenin dışında sınırlıysa sınırlıdır (@prop:ston-multiplier) ve $A^s$, ısı operatörlerinin bir integralidir (@prop:ston-fractional).
- Güçlü sürekli bir üniter grubun, $i A x = \lim_{t \to 0} (U(t) x - x)/t$ ile tanımlanan bir üreteci vardır (@def:ston-unitary-group, @def:ston-generator). Öz-eşlenik $A$ için $e^{itA}$, üreteci $A$ olan böyle bir gruptur (@prop:ston-exp, @ex:ston-translations, @ex:ston-rotations).
- Stone teoremi: her güçlü sürekli üniter grup, tek bir öz-eşlenik $A$ için $e^{itA}$'dır ve rezolvent, grubun Laplace dönüşümüdür (@thm:ston-stone, @eq:ston-resolvent-laplace).
- $D(A)$'nın $e^{itA}$ altında değişmez olan yoğun bir alt uzayı bir öz tanım kümesidir (@thm:ston-core). Demek ki $\mathcal{S}$, $-\Delta$ için ve genleşmelerin üreteci için bir öz tanım kümesidir; genleşmeler $-\Delta$'yı ve homojen potansiyelleri ölçekler (@prop:ston-dilation).
- Wiener teoremi: $|\langle x, e^{-itA} x \rangle|^2$'nin zaman ortalaması, $\mu_x$'in atomlarının karelerinin toplamına yakınsar (@thm:ston-wiener). $\mathcal{H}_{ac}$ üzerinde genlikler $0$'a yakınsar (@prop:ston-ac-decay).
- RAGE teoremi: kompakt bir operatör $\mathcal{H}_c$'deki durumları yalnızca zamanın $0$'a giden bir kesrinde görür ve $\mathcal{H}_{pp}$'deki yörüngeler göreli kompakttır (@thm:ston-rage). Bir tek bağlı durumu olan bir kuyu iki davranışı da gösterir (@ex:ston-sech-well).
- Trotter çarpım formülü, $A + B$, $D(A) \cap D(B)$ üzerinde öz-eşlenik iken, $e^{it(A + B)}$'yi $(e^{itA/n} e^{itB/n})^n$'nin güçlü limiti olarak yazar (@thm:ston-trotter). Hata, komütatörden gelmek üzere $1/n$ mertebesindedir ve simetrik çarpım için $1/n^2$ mertebesindedir (@eq:ston-lie-error).
- Bölünmüş adım yöntemi $e^{-itH}$'yi hızlı Fourier dönüşümüyle hesaplar, ayrık normu korur ve mertebesi $1$ ya da $2$'dir (@alg:ston-split-step, @eq:ston-lie-strang). Saf nokta ölçülerinin zaman ortalamaları, sinc terimlerinin toplamlarıdır (@alg:ston-time-mean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e^{itA}$ | öz-eşlenik bir $A$ operatörünün üniter grubu, yani $A$'nın $e^{it \lambda}$ fonksiyonu | @sec:ston-groups |
| $e^{-tA}$ | pozitif öz-eşlenik bir $A$ operatörünün ısı yarı grubu | @sec:ston-calculus |
| $\mathcal{H}_c$ | öz-eşlenik bir operatörün sürekli alt uzayı, yani $\mathcal{H}_{pp}$'nin ortogonal tümleyeni | @sec:ston-rage |
