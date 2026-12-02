Identifying a large asteroseismic sample of new slowly pulsating B stars from Gaia Data Release 4 and TESS

Abstract: 
	Context. Slowly Pulsating B (SPB) stars are massive main-sequence stars pulsating in high-order gravity (g) modes, which probe the
near-core conditions. However, population studies of their interior properties are limited by the small number of genuine SPB stars
with sufficient detected g modes.
	Aims. We seek to compose a sample of hundreds of confidently identified SPB stars detected in Gaia Data Release 4 and verified
using Transiting Exoplanet Survey Satellite (TESS) photometry.
	Methods. Significant frequencies were extracted using a standard pre-whitening method. We removed combination, harmonic, and
instrumental frequencies and checked for rotational modulation and eclipsing binaries. To confirm the SPB stars, we required at least
three independent frequencies in the g-mode frequency regime and a dereddened Gaia colour of GBP − GRP < −0.05.
	Results. In total, we confirmed 597 genuine SPB stars and placed them in the it Gaia DR4 colour-magnitude diagram. We estimated
their interior rotation rate from a linear regression model and, where possible, the surface rotation rate from rotational modulation.

4 electronic tables are provided: 
	- 2 tables (1 for the DR3-TESS sample, 1 for the DR4-TESS sample) containing 	information about all SPB candidates and confirmed SPB stars: catalogus_SPB_DR3.csv 	and catalogus_SPB_DR4.csv .
	- 2 tables (1 for the DR3-TESS sample, 1 for the DR4-TESS sample) containing 	information about the frequencies of all SPB candidates and confirmed SPB stars: 	frequencies_DR3.csv and frequencies_DR4.csv .

Clarification of some columns of catalogus_SPB_*.csv:
	n_sectors = number of TESS sectors available for their used pipeline
	n_freq = total number of frequencies extracted with StarShadow
	n_indep = total number of independent, non-instrumental, filtered frequencies that we consider as independent g-modes
	f_Gaia = their dominant frequency according to Gaia
	gaiaMatchesTESS = True if the dominant Gaia frequency matches a frequency of TESS

Clarification of some columns of frequencies_*.csv:
	n_freq = total number of frequencies extracted with StarShadow
	n_indep = total number of independent, non-instrumental, filtered frequencies that we consider as independent g-modes
	f_1 = frequency of the first frequency
	a_2 = amplitude of the first frequency
	p_1 = phase of the first frequency
	isIndependent_1 = True if this frequency is considered independent and non-instrumental, and thus considered as independent g-mode
