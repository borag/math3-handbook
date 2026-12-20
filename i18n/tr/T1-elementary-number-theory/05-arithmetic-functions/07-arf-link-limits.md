---
title: "Bağlantı: ortalamaların limitleri"
source: content/T1-elementary-number-theory/05-arithmetic-functions/07-arf-link-limits.md
source_hash: "ccb49267"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, N1'in okurları için @sec:arf-averages içindeki tahminleri limit olarak yeniden ifade eder. Sonraki bölümler ona dayanmaz.

## Ortalama mertebeler {#sec:arf-limits link=N1}

@sec:arf-averages içindeki sınırlar her $x \geq 1$ için geçerlidir ve hemen [[limit-of-sequence|limitler]] verir. @thm:arf-divisor-sum teoremindeki eşitsizlikleri $x \log x$ ile bölün: $D(x)/(x \log x)$ oranının 1'e uzaklığı $1/\log x$'ten küçüktür, dolayısıyla şu olur:
$$
\lim_{x \to \infty} \frac{1}{x \log x} \sum_{n \leq x} \tau(n) = 1 .
$$
$\tau(n)$'nin ortalama mertebesinin $\log n$ olduğu söylenir: her asal sayı için $\tau(n) = 2$ olsa da, $n \leq x$ üzerinden alınan $\tau(n)$ ortalaması $\log x$ gibi davranır. Aynı biçimde @prop:arf-phi-sum şunu verir:
$$
\lim_{x \to \infty} \frac{1}{x^2} \sum_{n \leq x} \varphi(n) = \frac{3}{\pi^2}, \qquad \lim_{N \to \infty} \frac{C(N)}{N^2} = \frac{6}{\pi^2} ,
$$
yani $\varphi(n)$'nin ortalama mertebesi $6n/\pi^2$'dir ve aralarında asal ikililerin yoğunluğu $6/\pi^2$'dir.

@lem:arf-harmonic ispatı, [[harmonic-series|harmonik seri]] için integral testidir. N1 bunu keskinleştirir: $H(n) - \log n$ farkı, [[euler-constant|Euler sabiti]] $\gamma = 0.5772\ldots$ değerine azalarak yakınsar ve hata $1/n$'den küçüktür. Bununla, @prop:arf-hyperbola içindeki hiperbol yöntemi şunu verir:
$$
\lim_{x \to \infty} \Big( \frac{D(x)}{x} - \log x \Big) = 2\gamma - 1 ,
$$
bu, @fig:arf-tau-average ile gösterilen eğrinin yaklaştığı limittir. D1 ve N1 gösterimiyle bu sonuçlar şöyle yazılır: $D(x) = x \log x + O(x)$, sonra $D(x) = x \log x + (2\gamma - 1)x + O(\sqrt{x})$ ve $\Phi(x) = 3x^2/\pi^2 + O(x \log x)$. Bu bölümün sınırları, $O$ içindeki sabitleri açık olarak verir.
