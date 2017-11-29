Welcome to the ComputacionEvolutivaCadena wiki!
vector<string> AdmAG::aplicarAGStandar()
{
	//Se llena la bodega con cromosomas de longitud variable
	//entre longMinCadena y longMaxCadena a partir de la tabla de simbolos
	int n = tamBodega;
	int min;
	int funcionAplicar;

	srand(time(0));
	//vector<CromosomaStandar> bodega(n);
	for(int i=0; i<n; i++)
	{
		int size = (int)(rand()%(longMaxCadena-longMinCadena+1) + longMinCadena);
		string cadena = generarCadena(size);
		//cout<<cadena<<endl;
		CromosomaStandar cr(cadena, vOriginal, vTablaSimbolos);
		bodega[i] = cr;

	}

	/*
	for(int i=0; i<n; i++)
		bodega[i].imprimirCr();
	system("pause");
	*/

	bodega = ordenar(bodega);

	CromosomaStandar cromosomaMejor = bodega[n-1];
   //	CromosomaStandar cromosomaPeor = bodega[0];
	//string cadenaAnterior = cromosomaMejor.getCadenaMedia();

	int valorEvaluacionAnterior = cromosomaMejor.getValorDeEvaluacion();

	//se llena un vector estadistico segun valor de evaluacion
	vector<int> vBodega(n);
	//int repeticiones = 0;

	int persistencia = 0;
	//cout<<"Tabla de simbolos="<<vTablaSimbolos.size()<<endl;
	//int combinacionesMinima = pow((double)vTablaSimbolos.size(), longMinCadena);
	//int limitePersistencia= (combinacionesMinima<=100) ? 2  :  vTablaSimbolos.size()*longMaxCadena;
	//int limitePersistencia = vTablaSimbolos.size()*pow((double)longMaxCadena,2.0);

	int limitePersistencia = 2*vTablaSimbolos.size()*longMaxCadena;
	while(persistencia<limitePersistencia && bodega[n-1].getTotalDistancia()!=0 )
	{
	//cout<<"Repeticion = "<<repeticiones<<endl;
	//seleccionar m cromosomas para realizar operaciones entre cromosomas
	//se hace por seleccion estadistica
	//lo metemos en un vector la función de evaluacion
	for(int i=0; i<n; i++)
		vBodega[i] = bodega[i].getValorDeEvaluacion();

	Estadistica<int> eBodega(vBodega);

	//cout<<"Minimo"<<eBodega.getMinimo()<<endl;
	min = abs(eBodega.getMinimo()) + 1;
	for(int i=0; i<n; i++)
		vBodega[i] += min;

	eBodega.setDatos(vBodega);

	//se escogen los cromosomas que pasan al matingPool
	unsigned int m = tamSeleccionados;//que sea par
	vector<CromosomaStandar> matingPool(m);
	for(unsigned int i=0; i<m; i++)
		matingPool[i] = bodega[eBodega.inversaAcumulada()];


	//se decide la función de modificación se se le va aplicar, si mutacion o oruce
	CromosomaStandar cr1, cr2;
	vector<CromosomaStandar> crResultante(2);
	vector<CromosomaStandar> crNuevos;

	for(unsigned int i=0; i<m; i+=2)
	{
		cr1 = matingPool[i];
		cr2 = matingPool[i+1];

		if( ((double)rand()/RAND_MAX) <= porcentajeMutacion )//al 50% mutacion, si es cero se hace mutacion
		{
			funcionAplicar = (int)(rand()%4);//Son 4 para mutacion
			switch (funcionAplicar)
			{
				case 0: crNuevos.push_back(cr1.desplazar());
						crNuevos.push_back(cr2.desplazar());
					break;
				case 1: crNuevos.push_back(cr1.eliminar(longMinCadena));
						crNuevos.push_back(cr2.eliminar(longMinCadena));
					break;
				case 2: crNuevos.push_back(cr1.insertar(longMaxCadena));
						crNuevos.push_back(cr2.insertar(longMaxCadena));
					break;
				default:crNuevos.push_back(cr1.modificar());
						crNuevos.push_back(cr2.modificar());

			}

		}
		else //cruce
		{
			funcionAplicar = (int)(rand()%2);//Son 2 para cruce
			switch (funcionAplicar)
			{
				case 0: crResultante = cruce1(cr1, cr2);
					break;
				default: crResultante = cruce2(cr1, cr2);
					break;

			}
			crNuevos.push_back(crResultante[0]);
			crNuevos.push_back(crResultante[1]);
		}
	}

	//se ordena el vector con los nuevos cromosomas
	//ordenar los cromosomas nuevos de menor a mayor
	crNuevos = ordenar(crNuevos);

	//se introduccen solamente los que mejoraron
	//introduccir solamente los que han mejorado
	//en este caso los que tienen mayor valor de evaluacion,
	//por los que tienen menor de evaluacion en la bodega
	int i = m-1, j=0;
	//int cont=0;
	while(j<n && i>=0 && crNuevos[i].getValorDeEvaluacion()> bodega[j].getValorDeEvaluacion())
		bodega[j++] = crNuevos[i--];
		//cont++;


	bodega = ordenar(bodega);
//	cromosomaMejor = bodega[n-1];
//	cromosomaPeor = bodega[0];

	//por valor de evaluacion
	if(cromosomaMejor.getValorDeEvaluacion() == valorEvaluacionAnterior)
		persistencia++;
	else
	{
		persistencia=0;
		valorEvaluacionAnterior = cromosomaMejor.getValorDeEvaluacion();
		//cadenaAnterior = cromosomaMejor.getCadenaMedia();
	}


	}

	bodega = ordenar(bodega);
//	cout<<endl;
	//se introducen los mejores en un vector, los mejores tienen valor de evaluacion mas grandes
	//se halla el minimo del valor total de la distancia(Levestein) y todos los registros que
	//tengan ese valor se meten al vector de los mejores
	int minTD = bodega[0].getTotalDistancia();
	for(int i=1; i<n-1; i++)
	if ( minTD > bodega[i].getTotalDistancia())
		minTD = bodega[i].getTotalDistancia();

	string cadenaMedia;
	vector<string> vMejores;

	for(int i=0; i<n-1; i++)
	if( bodega[i].getTotalDistancia() == minTD )
	{
		cadenaMedia = bodega[i].getCadenaMedia();
		if(vMejores.empty())
			vMejores.push_back(cadenaMedia);
		else
		if( !seEncuentraEnV(cadenaMedia,vMejores) )
			vMejores.push_back(cadenaMedia);
	}


	return vMejores;//bodega[n-1].getCadenaMedia();
}

vector<CromosomaStandar> AdmAG::getBodega()
{
	return bodega;
}

int AdmAG::getTamTablaSimbolos()
{
	return vTablaSimbolos.size();
}