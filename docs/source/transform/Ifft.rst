Ifft
====

Computes the Inverse Fast Fourier Transform (IFFT) of a frequency domain signal, converting it back to the time domain.
The IFFT transforms N frequency domain coefficients into N time domain samples using the inverse Cooley-Tukey algorithm.
This operation is the inverse of the FFT and reconstructs the original signal from its frequency representation.

.. code-block:: csharp

   Complex[] Ifft(double[] X, int n = 1)

**Parameters:**

* ``X``: The input frequency domain coefficients as a real-valued array. Typically represents the magnitude spectrum
  or real parts of frequency components. The array length should preferably be a power of 2 for optimal performance.
* ``n``: The normalization factor for the inverse transform. Default value is 1. When n = 1, standard normalization is applied.
  The result is scaled by 1/(n * N) where N is the length of the input array.

**Returns:**

An array of Complex numbers representing the reconstructed time domain signal. The length of the output
matches the input length, containing the time-domain samples as complex values.

.. admonition:: Example

   Compute the IFFT to reconstruct a time domain signal from frequency coefficients:
   
   .. code-block:: csharp
   
      // Create frequency domain coefficients (representing a DC component)
      double[] freqCoeffs = { 4.0, 0.0, 0.0, 0.0 };
      
      // Compute the IFFT
      Complex[] result = Ifft(freqCoeffs);
      
      // Output the reconstructed time domain signal
      for (int i = 0; i < result.Length; i++)
      {
          Console.WriteLine($"Sample {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
      }
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 11: 'Complex' does not contain a definition for 'Imaginary' and no accessible extension method 'Imaginary' accepting a first argument of type 'Complex' could be found (are you missing a using directive or an assembly reference?)
   
.. admonition:: Example

   Compute the IFFT with custom normalization to reconstruct a scaled signal:
   
   .. code-block:: csharp
   
      // Create frequency domain representation of a simple pattern
      double[] freqData = { 8.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 };
      
      // Compute the IFFT with normalization factor of 2
      Complex[] result = Ifft(freqData, 2);
      
      // Output the reconstructed signal
      for (int i = 0; i < result.Length; i++)
      {
          Console.WriteLine($"Time sample {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
      }
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 11: 'Complex' does not contain a definition for 'Imaginary' and no accessible extension method 'Imaginary' accepting a first argument of type 'Complex' could be found (are you missing a using directive or an assembly reference?)
   
