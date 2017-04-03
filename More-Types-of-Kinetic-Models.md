We currently have a Django model for Arrhenius kinetics. However, we need to make the following Kinetics models available as well:

 - KineticsData
   - Array of Temp Data
   - Array of rate coefficients
   - Minimum temp
   - maximum temperature
   - minimum pressure
   - maximum pressure
   - comment

 - ArrheniusEP
   - Pre-exponential factor A
   - Temperature exponent n
   - Evans Polanyi slope alpha
   - Activation energy E0
   - minimum temperature
   - maximum temperature
   - minimum pressure
   - maximum pressure
   - comment

 - MultiArrhenius
   - List of Arrhenius model instances
   - minimum temperature
   - maximum temperature
   - minimum pressure
   - maximum pressure
   - comment

 - PDepArrhenius
   - List of Pressures
   - List of Arrhenius objects (ordered to match each pressure)
   - Dictionary of chemical species vs efficiencies
   - Reaction order (???)
   - minimum temperature
   - maximum temperature
   - minimum pressure
   - maximum pressure
   - comment

 - MultiPDepArrhenius

 - Chebyshev
 - ThirdBody
 - Lindemann
 - Troe
 - constants.R