---
title: "Özet"
source: content/A10-homological-algebra/12-derived-categories/summary.md
source_hash: "cfbe4725"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathsf{D}(\mathcal{A})$ türetilmiş kategorisi, $\mathsf{K}(\mathcal{A})$'nın asiklik komplekslere göre Verdier bölümüdür (@def:dcat-derived-category). Morfizmaları $A \leftarrow W \to B$ çatılarıdır ve ancak ve ancak $f$ asiklik bir kompleks üzerinden çarpanlara ayrılıyorsa $Q(f) = 0$'dır (@prop:dcat-roofs).
- Komplekslerin her kısa tam dizisi seçkin bir üçgen verir. Üçüncü morfizması kohomolojide $-\delta$'dır (@thm:dcat-triangulated).
- $\mathcal{A}$, kohomolojisi yalnızca $0$ derecesinde olan komplekslerin tam alt kategorisidir (@thm:dcat-embedding).
- $\operatorname{Ext}^n(A, B) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, B[n])$. Yoneda çarpımı bileşkedir ve bir $\xi$ genişlemesinin üçüncü morfizması $-c(\xi)$'dir (@thm:dcat-ext).
- İnjektif nesnelerin alttan sınırlı bir kompleksine giden morfizmalar için çatı gerekmez. Dolayısıyla yeterince injektif nesne varsa $\mathsf{D}^+(\mathcal{A})$, $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$'dır (@thm:dcat-injectives).
- Noether bir halka üzerinde, kohomolojisi sonlu üreteçli olan sınırlı bir kompleks, sonlu üreteçli modüllerin sınırlı bir kompleksine izomorftur (@prop:dcat-finitely-generated).
- Her modül kompleksinin, teleskoplarla, K-projektif ve K-injektif birer çözülümü vardır (@thm:dcat-unbounded). Terimleri serbest olan bir kompleks K-projektif olmayabilir (@ex:dcat-not-k-projective).
- Kalıtsal bir halka üzerinde her kompleks, kaydırılmış kohomoloji modüllerinin toplamıdır, ama doğal bir biçimde değil (@thm:dcat-hereditary). Genel olarak, kohomolojisi $0$ ve $m$ derecelerinde olan bir kompleksin $\operatorname{Ext}^{m+1}$'de bir sınıfı vardır ve bu sorunun yanıtını o belirler (@prop:dcat-two-degrees).
- Bir t-yapısının kalbi bir Abel kategorisidir (@thm:dcat-heart). Tek bir kategorinin birkaç kalbi olabilir (@prop:dcat-tilt).
- Bir modül kompleksi ancak ve ancak kompakt ise mükemmeldir (@thm:dcat-perfect). Global boyutu sonlu olan Noether bir halka üzerinde bu, toplam kohomolojisinin sonlu üreteçli olması demektir (@prop:dcat-perfect-finite).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{D}(\mathcal{A})$ | bir Abel kategorisinin türetilmiş kategorisi | @sec:dcat-definition |
| $\mathsf{D}^b(\mathcal{A})$ | kohomolojisi sınırlı olan parça; aynı biçimde, bir yandan sınır için $+$ ve $-$ ile | @sec:dcat-definition |
| $\mathsf{D}(R)$ | bir $R$ halkası üzerindeki sol modüllerin türetilmiş kategorisi | @sec:dcat-definition |
| $\mathsf{K}^+(\operatorname{Inj}\mathcal{A})$ | injektif nesnelerin alttan sınırlı komplekslerinin homotopi kategorisi | @sec:dcat-injectives |
| $\mathsf{mod}_R$ | sonlu üreteçli sol $R$-modüllerinin kategorisi | @sec:dcat-injectives |
| $e(X)$ | iki kohomoloji nesnesi olan bir $X$ kompleksinin sınıfı | @sec:dcat-hereditary |
| $\mathcal{T}^{\le 0}$ | üçgenlenmiş bir kategori üzerindeki bir t-yapısının sol yarısı | @sec:dcat-t-structures |
| $\mathcal{T}^{\ge 1}$ | üçgenlenmiş bir kategori üzerindeki bir t-yapısının sağ yarısı | @sec:dcat-t-structures |
| $tG$ | bir $G$ değişmeli grubunun burulma alt grubu | @sec:dcat-t-structures |
