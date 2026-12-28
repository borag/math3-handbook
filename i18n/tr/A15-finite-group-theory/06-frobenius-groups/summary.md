---
title: "Özet"
source: content/A15-finite-group-theory/06-frobenius-groups/summary.md
source_hash: "fbfd7049"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Frobenius grubunun üç betimlemesi vardır (@prop:frbg-descriptions). Aşikâr kesişimli bir $H = N_G(H)$ alt grubu bulunan bir gruptur. İki noktayı yalnızca 1'in sabit bıraktığı geçişli bir gruptur. Sabit noktasız bir etkiyle kurulan bir yarı direkt çarpımdır.
- $H$'nin eşlenikleri $H$ ile yalnızca $H$'nin bir $M$ normal alt grubunun içinde kesişiyorsa $G$'nin, $G = NH$ ve $N \cap H = M$ olan bir $N$ normal alt grubu vardır (@thm:frbg-frobenius-wielandt).
- Bir tümleyenin Sylow alt grupları devirlidir ya da genelleştirilmiş kuaterniyon grubudur. $|H|$ çift sayı ise mertebesi 2 olan eleman $N$'nin elemanlarını terslerine götürür ve $N$ değişmelidir (@thm:frbg-complement-sylow, @prop:frbg-even).
- $\alpha$, sonlu bir grubun sabit noktasız bir otomorfizması ise $x \mapsto x^{-1}\alpha(x)$ birebir örtendir ve $\alpha$ tam olarak bir Sylow $p$-alt grubunu kendisine götürür (@prop:frbg-automorphism).
- Mertebesi asal olan sabit noktasız bir otomorfizması bulunan sonlu bir grup nilpotenttir. Demek ki Frobenius çekirdekleri nilpotenttir (@thm:frbg-thompson, @cor:frbg-kernel).
- Sonlu bir kesin 2 kat geçişli grup, bir yakın cismin $x \mapsto x \circ a + b$ dönüşümlerinden oluşur (@thm:frbg-sharply).
- Bir $A$ TI alt grubunun normalleyeninden indükleme, $A^\#$ dışında 0 olan sınıf fonksiyonlarının iç çarpımlarını korur. Bu, istisnai karakterleri verir (@thm:frbg-isometry, @prop:frbg-exceptional).
- Bir permütasyon grubunun çekirdeği, her yeni üreteç için bir yan kümeden bulunur (@alg:frbg-kernel).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $N$, $H$ | bir Frobenius grubunun çekirdeği ve bir tümleyeni | @sec:frbg-descriptions |
| $a \circ b$ | bir yakın cisimde çarpım | @sec:frbg-near-fields |
| $A^\#$ | bir $A$ alt grubunun 1'den farklı elemanlarının kümesi | @sec:frbg-exceptional |
| $\Theta_i$ | $G$'nin istisnai karakterleri | @sec:frbg-exceptional |
