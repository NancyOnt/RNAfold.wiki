Welcome to the RNAfold wiki!

# RNAfold

**INPUT**

Para obtener la información de Gen_ID y secuencia RegReg se pidió la info a TablaInfoRiboswitches con sort y cut -f -d$\t :

	sort -k8n TablaInfoRiboswitches | cut -f2 -f10 -d$'\t' > RegRegIDsecuence


Para generar el archivo de formato FASTA de RNAfold  se utilizaron dos comandos de sistema (sed -e y tr).

	para a partir de este formato: tpr-Tpau_3748	gaccgtgcga

* sed para editar la cadena y poner el >

	sed -E 's/^\(.*\)/>\1/' RegRegIDsecuenceReducido > RegRegIDsecuenceReducido.fa
	
	generar este: >tpr-Tpau_3748	gaccgtgcga


* tr para transformar el tabulador por un enter

	tr "\t"  "\n" < RegRegIDsecuenceReducido.fa > RegRegIDsecuence.fa

hay que tener cuidado en el momento de dar un archivo de entrada, de dar otro nombre al de salida
	
	y finalmente este:
	
	´>´tpr-Tpau_3748
	gaccgtgcga


**COMANDO RNAfold**

Comando de análisis de las estructuras secundarias de RegReg

**RNAfold < RegRegIDsecuence.fa > MFE_RegRegIDsecuence.fa**