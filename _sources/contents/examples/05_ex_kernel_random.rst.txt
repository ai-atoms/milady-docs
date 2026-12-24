
.. _`ex:kernel-random`:

Kernel regression using a random kernel
----------------------------------------

Here we provide an example of input file to perform kernel noise ML
(KNML) fit for Fe using random features (``kernel_type=7``). The relevant
files are provided in ``examples/kernel_r_fe_bso4``.

Like every kernel fit, this is one run, ``ml_type=1``. The random
features need no sparse points, so the run has neither the LML fit nor
the selection of the sparse points that come before the kernel fit in
the :ref:`polynomial-kernel example<ex:kernel-poly>`: it draws the
features and goes to the fit.

.. code-block:: fortran
   :emphasize-lines: 5,17-22

   &input_ml
   debug=.false.

   !ML model
   ml_type=1                  !set 1 to perform kernel fit
   desc_forces=.true.         !set true to fit the forces

   !Define your system
   chemical_elements=" Fe "   !provide the system composition

   !Descriptor settings
   r_cut=4.7d0                !set the cutoff distace Rc
   descriptor_type=9          !set 9 for bispectrum SO4
   j_max=4                    !angular moment for bispectrum SO4

   !Kernel settings
   kernel_type=7              !set 7 for random features
   kernel_random_type=1       !1 Fourier features (default), 2 Fourier with the covariance
                              !of the database, 3 products of projections
   np_kernel_full=2000        !number of random features
   sigma_kernel=0.02          !amplitude of the features, must be set
   !length_kernel=0.707106    !length scale of the frequencies (the default)

   &end

``np_kernel_full`` is here the number of random features: it plays the
part of the number of sparse points of the other kernels, and sets the
number of kernel columns of the design matrix. ``length_kernel`` is the
parameter to scan (:ref:`Kernels<sec:kernel>`).

As for every fit, the output starts with an estimate of the memory per
MPI rank (lines ``ML memory:``) and ends with the peak that was measured
(:ref:`Parallel runs and memory<sec:kernel_memory>`).
