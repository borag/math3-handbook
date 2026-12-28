---
title: Özet
source: content/P5-information-theory/06-universal-coding/summary.md
source_hash: "cd9c1824"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $n$ uzunluğundaki kelimeler için bir kod ile bu kelimeler üzerindeki bir dağılım, 2 bit farkıyla aynıdır. Ortalama fazladan maliyet fazlalık, bir metindeki fazladan maliyet pişmanlıktır (@def:lziv-regret).
- Önce saymanın pişmanlığı en çok $\log (n + 1)$'dir (@prop:lziv-two-part). Bu, her sayıma 1 ekleyen kuralla aynı dağılımdır.
- $\frac12$ ekleyen tahmin edicinin pişmanlığı $n$ bitlik her metinde en çok $\frac12 \log n + 1$'dir (@thm:lziv-kt). $k$ bitlik bağlamlarla bu bedel $2^k$ kez ortaya çıkar (@prop:lziv-contexts).
- Her dağılım bir parada en az $\frac12 \log n - 1.9$ bit öder (@thm:lziv-minimax-lower).
- Lempel-Ziv ayrıştırması bir metni, her biri eski bir öbek ve bir yeni harf olan öbeklere böler. $n$ harflik bir metnin en çok $(1 + \delta_n) \frac n{\log_m n}$ öbeği vardır (@lem:lziv-phrase-count).
- Her metinde $c \log c$, en çok $k$ mertebeli her modelin maliyeti ile $n \, \eta_k(n)$'nin toplamıdır (@prop:lziv-individual). Demek ki kod her ergodik kaynağın entropi oranına ulaşır (@thm:lziv-optimal).
- Ergodik bir kaynakta bir harf geri gelene kadar geçen ortalama süre, 1 bölü harfin olasılığıdır (@thm:lziv-kac). Bir kelimenin son yerini gösteren bir işaretçinin, yaklaşık 1 bölü olasılığının logaritması kadar biti vardır (@thm:lziv-past).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p_\theta$ | 1 gösterme olasılığı $\theta$ olan bir paranın $n$ atışının dağılımı | @sec:lziv-redundancy |
| $q^*$ | önce sayımı seçen dağılım, bütün $p_\theta$'ların ortalamasına eşittir | @sec:lziv-redundancy |
| $\kappa(a, b)$ | $a$ sıfır ve $b$ bir için olasılıkların çarpımı | @sec:lziv-kt |
| $c(x^n)$ | $x^n$'nin öbeklerinin sayısı | @sec:lziv-parsing |
| $L(x^n)$ | Lempel-Ziv kod kelimesinin bit cinsinden uzunluğu | @sec:lziv-parsing |
| $\delta_n$ | öbeklerin sayısı için sınırdaki düzeltme | @sec:lziv-parsing |
| $C_Q(x^n)$ | $k$ mertebeli bir $Q$ modeli için $x^n$'nin maliyeti | @sec:lziv-optimal |
| $c_{\ell, s}$ | $\ell$ harfli ve durumu $s$ olan öbeklerin sayısı | @sec:lziv-optimal |
| $\eta_k(n)$ | $k$ mertebeli modellere göre harf başına kayıp | @sec:lziv-optimal |
| $R$ | bir harf ya da kelime geri gelene kadar geçen süre | @sec:lziv-recurrence |
| $E(k)$ | $k$ tam sayısının kod kelimesi | @sec:lziv-recurrence |
