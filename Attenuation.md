
# Compiling
The attenuation implementation requires libxsmm. To install it:  
+ `git clone https://github.com/hfp/libxsmm`  
+ `cd libxsmm`  
+ `make generator`  
(on supermuc, the python module should be loaded)  
+ Add libxsmm/bin to the PATH environment variable  
+ Add in SeisSol build configuration script:  
`equations = 'viscoelastic2'`  
`numberOfMechanisms = 3`  

# Dispersion 

The attenuation implementation implies dispersion in P and S wave velocities: that why we need to define a central frequency at which Vp/Vs are exact. In addition, the effective Q values are not exactly equal to the desired Q, but are oscillating around those values. The variation of Vp, Vs, Qp and Qs with frequency can be visualized using this script:  
https://github.com/SeisSol/SeisSol/blob/master/preprocessing/science/ViscoelasticModComp.m  

# Additionnal parameters

+ Inside the parameter file of Seissol  
`Anelasticity=1`  
`nMechanisms = 3`  
`FreqCentral=2.5 `  
`FreqRatio=100`  
`MaterialFileName = test.def`  

+ Additionnal material file (here test.def)  
`1          !number of layers`  
`3          ! Mechanisms`  
`2.5        ! Central frequency`  
`100.       ! Frequency Ratio`  
`1 2670.0 3.203812032e10 3.204375936e10 69.3 155.9 !rho, mu, lambda, Qp, Qs`  

# hard coded in ini_model.f90

example

        if (EQN%Anelasticity.EQ.1) THEN
           DO iElem=1, MESH%nElem
              MaterialTmp(:) = EQN%MODEL(1,:)
              MaterialVal(iElem,1:3) = MaterialTmp(1:3)
              EQN%LocAnelastic(iElem) = 1                                        ! Mark element with anelastic material
              CALL ini_ATTENUATION(Theta,w_freq,Material_INF,MaterialTmp,EQN)    ! Initialize anelastic coefficients for this zone     
              MaterialVal(iElem,2:EQN%AneMatIni-1) = Material_INF(:)             ! Set unrelaxed material properties for this zone.                                                                      !
              ! Fill MaterialVal vector for each element with anelastic coefficients w_freq and theta 
              DO iMech = 1, EQN%nMechanisms
                 MaterialVal(iElem,EQN%AneMatIni+4*(iMech-1))             = w_freq(iMech)
                 MaterialVal(iElem,EQN%AneMatIni+4*(iMech-1)+1:EQN%AneMatIni+4*(iMech-1)+3) = Theta(iMech,:)
              ENDDO
           ENDDO
        ELSE
           MaterialVal(:,1) = EQN%rho0
           MaterialVal(:,2) = EQN%mu
           MaterialVal(:,3) = EQN%lambda
        ENDIF

# hard coded in readpar.f90

example  

    CASE(XXX)
      if (EQN%Anelasticity.EQ.1) THEN
      logInfo0(*) 'Material properties are read from file : ', TRIM(EQN%MaterialFileName)
      CALL OpenFile(                                        &
            UnitNr       = IO%UNIT%other01                , &
            Name         = EQN%MaterialFileName           , &
            create       = .FALSE.                          )
      logInfo(*) 'Reading material property file ...  '
      READ(IO%UNIT%other01,'(i10,a)') EQN%nLayers, cdummy             ! Number of different material zones
      READ(IO%UNIT%other01,'(i10,a)') EQN%nMechanisms, cdummy         ! Number of different attenuation mechanisms
      logInfo(*) 'Model has ',EQN%nMechanisms,' attenuation mechanisms.'
      READ(IO%UNIT%other01,*) EQN%FreqCentral                             ! Central frequency of the absorption band (in Hertz)
      logInfo(*) 'with central frequency ',EQN%FreqCentral
      READ(IO%UNIT%other01,*) EQN%FreqRatio                               ! The ratio between the maximum and minimum frequencies of our bandwidth
      logInfo(*) 'and frequency ratio ',EQN%FreqRatio

      EQN%nBackgroundVar  = 3 + EQN%nMechanisms * 4
      EQN%nAneMaterialVar = 5        ! rho, mu, lambda, Qp, Qs
      EQN%nVarTotal = EQN%nVar + EQN%nAneFuncperMech*EQN%nMechanisms                                                    !
      EQN%AneMatIni = 4                                                  ! indicates where in MaterialVal begin the anelastic parameters 

      ALLOCATE(EQN%MODEL(1:EQN%nLayers,EQN%nAneMaterialVar))
      DO i = 1,EQN%nLayers
           READ(IO%UNIT%other01,*) intDummy, EQN%MODEL(i,:)
      ENDDO
      CLOSE(IO%UNIT%other01)
      else
        logInfo0(*) 'Jacobians are globally constant with rho0, mu, lambda:'
        logInfo0(*) ' rho0 = ', EQN%rho0     ! (1)
        logInfo0(*) ' mu = ', EQN%mu       ! (2)
        logInfo0(*) ' lambda = ', EQN%lambda   ! (3)
      endif
