---
title: Özet
source: content/A6-modules/10-semisimple-modules/summary.md
source_hash: "b03b89b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir modül, $0$ olmadığında ve $0$ ile kendisinden başka alt modülü bulunmadığında basittir (@def:ssm-simple-module). Basit modüller, $\mathfrak{m}$ bir maksimal sol ideal olmak üzere $R/\mathfrak{m}$ modülleridir (@prop:ssm-simple-cyclic): $\mathbb{Z}$ üzerinde $\mathbb{Z}/p$, $k[x]$ üzerinde $k[x]/(p)$ ve $M_n(D)$ üzerinde $D^n$ (@prop:ssm-matrix-simple). Sıfırdan farklı her devirli modülün basit bir bölüm modülü vardır (@cor:ssm-simple-quotient).
- Basit modüller arasındaki bir dönüşüm $0$ ya da bir izomorfizmadır. Bu yüzden basit bir modülün endomorfizma halkası bir bölme halkasıdır (@thm:ssm-schur). Cebirsel kapalı bir cisim üzerinde ve sonlu boyutta bu halka cismin kendisidir (@prop:ssm-schur-closed). $\mathbb{R}$ üzerinde $\mathbb{C}$ olabilir.
- Bir modül, basit alt modüllerin toplamı olduğunda yarı basittir. Bu durum ancak ve ancak modül basit alt modüllerin direkt toplamı ise ve ancak ve ancak her alt modülün bir tümleyeni varsa gerçekleşir (@thm:ssm-equivalent). Yarı basit modüllerin alt modülleri, bölüm modülleri ve direkt toplamları yarı basittir (@prop:ssm-sub-quotient).
- Bir operatörün $V_A$ modülü, ancak ve ancak minimal polinomun kare çarpanı yoksa yarı basittir (@thm:ssm-operator). @alg:ssm-test bunu $\mathbb{Q}$ üzerinde $\gcd(m_A, m_A')$ ile karara bağlar. Boyutu en az $2$ olan bir Jordan bloğu yarı basit değildir.
- $k[C_n] \cong k[x]/(x^n - 1)$ halkası ancak ve ancak $\operatorname{char} k \nmid n$ ise yarı basittir. $\mathbb{Q}$ üzerinde basit toplam terimleri, $d \mid n$ için $\varphi(d)$ boyutlu $\mathbb{Q}[x]/(\Phi_d)$ cisimleridir (@thm:ssm-cyclic-group, @alg:ssm-cyclic). $\mathbb{F}_2[C_2]$ üç alt modüle sahiptir ve yarı basit değildir (@prop:ssm-f2-c2).
- Yarı basit bir modül, izotipik bileşenlerinin direkt toplamıdır (@prop:ssm-isotypic) ve $\operatorname{End}(S_1^{n_1} \oplus \dots \oplus S_r^{n_r}) \cong \prod M_{n_i}(D_i)$ izomorfizması geçerlidir (@thm:ssm-end-isotypic). $S$'nin katlılığı $\dim_D \operatorname{Hom}_R(S, M)$ sayısıdır (@prop:ssm-multiplicity). Kaide, en büyük yarı basit alt modüldür (@def:ssm-socle). $\mathbb{Z}/n$ modülünün kaidesi, mertebesi $n$'yi bölen asalların çarpımı olan devirli bir gruptur (@prop:ssm-socle-zn).
- Bir halka, kendi üzerinde sol modül olarak yarı basit olduğunda yarı basittir (@def:ssm-semisimple-ring). O zaman her modül yarı basit ve projektiftir (@thm:ssm-ring-modules), halka sonlu sayıda basit sol idealin toplamıdır ve sonlu sayıda basit modülü vardır (@cor:ssm-ring-finite). Bölme halkaları üzerindeki matris halkaları ve bunların sonlu çarpımları yarı basittir (@prop:ssm-matrix-ring). $\mathbb{Z}$ ve $k[x]$ ise yarı basit değildir.
