---
title: "Yarı basit gruplarda kafesler"
source: content/G12-lie-groups/12-lattices/10-mahl-link-g30.md
source_hash: "58b35597"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, G30 Kafesler ve Rijitlik cildinin konusu olan genel kafesler teorisine doğru ileriye bakar. Öteki kısımlar onu kullanmaz. Üç teoremi ispatsız ifade eder.

## Bütün kafesler hakkında üç teorem {#sec:mahl-link-g30-theorems}

Bazı grupların kafes olduğunu ispatladık. Karşıt yön, yarı basit bir $G$ Lie grubundaki bilinmeyen bir $\Gamma$ kafesi için neyin doğru olduğunu sorar. Yanıt şudur: $\Gamma$, $G$ hakkında çok şey bilir ve $\Gamma$ çoğu zaman aritmetikten gelir.

**Yoğunluk.** $G$, kompakt çarpanı olmayan bağlantılı bir yarı basit Lie grubu, $\Gamma$, $G$'de bir kafes ve $\rho$, $G$'nin sonlu boyutlu gerçek bir vektör uzayı üzerindeki bir temsili olsun. Borel'in *yoğunluk teoremi*, her $\rho(g)$ matrisinin, $\gamma \in \Gamma$ olan $\rho(\gamma)$ matrislerinin bir doğrusal bileşimi olduğunu söyler [@borel1960]. Demek ki $\Gamma$ altında değişmez olan bir alt uzay $G$ altında da değişmezdir. $SL(n, \mathbb{Z})$ için bunu standart temsilde görebiliriz: $I$ ve $i \ne j$ olan $I + E_{ij}$ matrisleri, çarpımlarıyla birlikte, bütün matrisleri gerer.

**Rijitlik.** $\mathbb{R}^n$'de bir tabandaki her küçük değişiklik yeni bir kafes verir. Yarı basit bir grupta bir kafesteki küçük bir değişiklik genellikle yalnızca eşlenik bir kafes verir. Bu *yerel rijitlik*, indirgenemez olan, yani sonlu indeks farkıyla iki çarpandaki kafeslerin çarpımı olmayan kokompakt kafesler için bir teoremdir. Burada $G$ bağlantılıdır, kompakt çarpanı yoktur ve yerel olarak $SL(2, \mathbb{R})$ grubu değildir. [@raghunathan1972; @margulis1991] kitapları böyle teoremleri ele alır. İstisna gerçekten vardır: cinsi $2$ ya da daha büyük olan hiperbolik yüzeylerin biçimleri çok parametreli aileler oluşturur ve her yüzey $PSL(2, \mathbb{R})$'de kokompakt bir kafes verir.

**Aritmetiklik.** Bu bölümün $SL(n, \mathbb{Z})$ ve $H_{\mathbb{Z}}$ kafesleri matris gruplarının tam sayı noktalarıdır. $G$'nin bağlantılı, merkezinin sonlu olduğunu ve kompakt çarpanı bulunmadığını, $\Gamma$'nın da indirgenemez olduğunu varsayalım. Ayrıca $G$'nin, $\mathbb{R}^2$'ye izomorf olan ve adjoint matrisleri $\mathbb{R}$ üzerinde köşegenleştirilebilen kapalı bir alt grup içerdiğini varsayalım (*gerçek rank* en az $2$'dir). Margulis'in bir teoremi, o zaman $\Gamma$'nın *aritmetik* bir grup olduğunu söyler. Bu, $\Gamma$'nın, sonlu indeks ve kompakt çarpanlar farkıyla, rasyonel katsayılı polinomlarla tanımlanan bir matris grubunun tam sayı noktalarının grubu olduğu anlamına gelir [@margulis1991]. $SL(n, \mathbb{R})$ grubunun gerçek rankı $n - 1$'dir, dolayısıyla $SL(3, \mathbb{R})$'deki bütün kafesler aritmetiktir. $SL(2, \mathbb{R})$'de bu yanlıştır. İçinde birbirine eşlenik olmayan, sayılamaz sayıda kokompakt kafes vardır, ama eşleniklik farkıyla yalnızca sayılabilir sayıda aritmetik kafes vardır.
