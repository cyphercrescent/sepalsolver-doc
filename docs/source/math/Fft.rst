

Fft
===

   Computes the Fast Fourier Transform (FFT) of a real-valued signal using the Cooley-Tukey algorithm.
   The FFT transforms a signal from the time domain to the frequency domain, converting N real samples 
   into N/2+1 complex frequency components. The algorithm has O(N log N) computational complexity.

.. code-block:: csharp

   Complex[] Fft(double[] X, int n = 1)

*Parameters:*
   *X*:   The input real-valued signal array in the time domain. The array length should preferably be a power of 2    for optimal performance, though the algorithm can handle arbitrary lengths through zero-padding.
   *n*:   The normalization factor for the transform. Default value is 1. When n = 1, no normalization is applied.   For other values, the result is divided by n^(length of transform).

returns

   An array of Complex numbers representing the frequency domain coefficients. The length of the output
   is N/2+1 where N is the length of the input array, containing frequencies from 0 Hz to the Nyquist frequency.

.. admonition:: Example 

   Compute the FFT of a simple sine wave signal:
   
   .. code-block:: csharp

       // Create a sine wave signal
       double[] signal = new double[8];
       for (int i = 0; i < signal.Length; i++)
       {
           signal[i] = Sin(2 * pi * i / 8);
       }
       
       // Compute the FFT
       Complex[] result = Fft(signal);
   
       // Output the results
       for (int i = 0; i < result.Length; i++)
       {
           Console.WriteLine($"Bin {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 14: 'Complex' does not contain a definition for 'Imaginary' and no accessible extension method 'Imaginary' accepting a first argument of type 'Complex' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Bin 0: 0.000000 + 0.000000i
   Bin 1: 0.000000 + -4.000000i
   Bin 2: 0.000000 + 0.000000i
   Bin 3: 0.000000 + 0.000000i
   Bin 4: 0.000000 + 0.000000i
   </terminal>

.. admonition:: Example 

   Compute the FFT of a DC signal with custom normalization:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using System.Numerics;
       using static SepalSolver.Math;
        
       // Create a constant DC signal
       double[] dcSignal = { 1.0, 1.0, 1.0, 1.0 };
   
       // Compute the FFT with normalization factor of 2
       Complex[] result = Fft(dcSignal, 2);
   
       // Output the results
       for (int i = 0; i < result.Length; i++)
       {
           Console.WriteLine($"Frequency bin {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 10: Cannot implicitly convert type 'SepalSolver.Complex[]' to 'System.Numerics.Complex[]'

   <terminal>
   Frequency bin 0: 0.250000 + 0.000000i
   Frequency bin 1: 0.000000 + 0.000000i
   Frequency bin 2: 0.000000 + 0.000000i
   </terminal>
