---
title: "Özet"
source: content/N7-functional-analysis/11-banach-algebras/summary.md
source_hash: "a1448e4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Mutlak yakınsak Fourier serileri $W$ Wiener cebirini oluşturur ve $\lVert f g \rVert_W \le \lVert f \rVert_W \lVert g \rVert_W$ olur (@eq:gelf-product). $1/(2 + \cos t)$'nin katsayıları, $r = 2 - \sqrt3$ olmak üzere, $(-r)^{|n|} / \sqrt3$'tür (@eq:gelf-two-plus-cos).
- Bir Banach cebirinin $\lVert a b \rVert \le \lVert a \rVert \lVert b \rVert$ olan bir çarpımı vardır (@def:gelf-banach-algebra). Tersinir elemanları açık bir küme oluşturur (@prop:gelf-units-open). Her spektrum kompakttır ve boş değildir (@prop:gelf-spectrum); $r(a)$ için Gelfand formülü geçerlidir (@prop:gelf-radius). Bir Banach bölme cebiri $\mathbb{C}$'dir (@thm:gelf-mazur).
- Karakterlerin normu $1$'dir (@lem:gelf-character-norm). Çekirdekleri maksimal ideallerdir ve $a$, ancak ve ancak hiçbir karakter $a$'da sıfır değilse tersinirdir (@prop:gelf-maximal). Karakter uzayı kompakttır (@thm:gelf-compact-space). Bu uzay $C(K)$ için $K$ (@prop:gelf-ck-characters), $\ell^1(\mathbb{Z})$ için çember (@prop:gelf-l1-characters), $\ell^1(\mathbb{N})$ ve $\mathcal{A}(\mathbb{D})$ için kapalı disktir (@prop:gelf-disc).
- Gelfand dönüşümü $C(\Delta(A))$'ya bir homomorfizmadır, $\hat{a}$'nın görüntü kümesi $\sigma(a)$'dır ve $\lVert \hat{a} \rVert_\infty = r(a)$ olur (@thm:gelf-transform). $\ell^1(\mathbb{Z})$ için bu dönüşüm Fourier serisidir ve bu, Wiener lemmasını verir (@thm:gelf-wiener). $1/f$'nin katsayıları FFT ile hesaplanır (@alg:gelf-inverse).
- Bir C*-cebirinde $\lVert a^* a \rVert = \lVert a \rVert^2$'dir (@def:gelf-c-star). Öz-eşlenik elemanların spektrumları gerçektir ve normal $a$ için $r(a) = \lVert a \rVert$ olur (@prop:gelf-self-adjoint-real). Birimli değişmeli bir C\*-cebiri $C(\Delta(A))$'dır (@thm:gelf-naimark).
- Normal bir $T \in B(H)$ için, $C(\sigma(T))$'den $C^*(T)$ üzerine, işlemlere saygı gösteren ve $z$'yi $T$'ye gönderen tek bir izometrik $f \mapsto f(T)$ dönüşümü vardır (@thm:gelf-functional-calculus). Bu dönüşüm $\sigma(f(T)) = f(\sigma(T))$ eşitliğini sağlar (@prop:gelf-spectral-mapping). Pozitif bir operatörün karekökünü ve kutupsal ayrışımı verir (@prop:gelf-square-root).
- $g \in C[0, 1]$ için $M_g = g(M)$ ve $\sigma(M_g) = g([0, 1])$ olur (@cor:gelf-multiplication). $L^1(\mathbb{R})$'nin karakterleri Fourier dönüşümünün değerleridir. Wiener'in Tauber türü teoremi, $\zeta(1 + i t) \ne 0$ ile birlikte, asal sayı teoremini verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W$ | mutlak yakınsak Fourier serilerinin Wiener cebiri | @sec:gelf-examples |
| $\ell^1(\mathbb{Z})$ | evrişim çarpımıyla, $\mathbb{Z}$ üzerindeki toplanabilir diziler | @sec:gelf-algebras |
| $\mathcal{A}(\mathbb{D})$ | disk cebiri | @sec:gelf-algebras |
| $\mathbb{T}$ | modülü 1 olan karmaşık sayıların çember grubu | @sec:gelf-algebras |
| $\Delta(A)$ | değişmeli bir $A$ Banach cebirinin karakter uzayı | @sec:gelf-characters |
| $\hat{a}$ | $a$'nın Gelfand dönüşümü | @sec:gelf-transform |
| $a^*$ | bir Banach *-cebirinin $a$'ya uygulanan involüsyonu | @sec:gelf-c-star |
| $C^*(T)$ | $T$'nin ürettiği $C^*$-cebiri | @sec:gelf-c-star |
| $f(T)$ | normal bir $T$ operatörünün sürekli fonksiyonel hesabı | @sec:gelf-functional-calculus |
| $\sqrt{T}$ | pozitif bir $T$ operatörünün pozitif karekökü | @sec:gelf-functional-calculus |
