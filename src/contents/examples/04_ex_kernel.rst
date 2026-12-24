
.. _`ex:kernel-poly`:

Kernel regression using polynomial kernel
-----------------------------------------

Here we provide an example of input file to perform kernel noise ML
(KNML) fit for W. The relevant files are provided in
``examples/kernel_poly_w_bso4``.

A kernel fit is one run, ``ml_type=1``. The run chains three phases
(:ref:`One run<sec:kernel_one_run>`), each one releasing its memory before the next:

#. a LML fit with the same descriptor, which writes the linear potential
   ``bso4_snap1_params.pot``;

#. the selection of the representative atomic environments of the
   database, the sparse points that define the kernel: ``kernel_matrix.dat``;

#. the kernel fit, which writes the kernel potential
   ``bso4_kernl_params.pot`` and ``kernel.xml``.

.. note::

   Until December 2026 these were three runs in the same directory, with three
   input files (``ml_type=0``, ``ml_type=-2`` with
   ``write_kernel_matrix=.true.``, then ``ml_type=1``). The input file of the
   third run is the input file of the one run.

Problem: we want a kernel fit based on BSO4 descriptor, for W.

The input is the file ``vacancy.ml``: the model and the descriptor, the
options of the selection of the sparse points, and the kernel.

.. code-block:: fortran
   :emphasize-lines: 5,19-26,28-32

   &input_ml
   debug=.false.

   !ML model               
   ml_type=1                  !set 1 to perform kernel fit
   mld_order=1               !set 1 for linear regression
   mld_fit_type=4            !lapack full SVD with rank estimation
   desc_forces=.true.         !set true to fit the forces

   !Define your system
   fix_no_of_elements=1       !the number of chemical species in the system
   chemical_elements=" W "    !the system composition, ordered as in DB files

   !Descriptor settings
   r_cut=5.0d0                !set the cutoff distace Rc
   descriptor_type=9          !set 9 for bispectrum SO4
   j_max=4.0                  !angular moment for bispectrum SO4

   !Selection of the sparse points
   n_pca=3                    !set 3 (default)
   classes_for_mcd="07 08 13" !classes of the reference pool.
   
   !Choose the classes more close to the bulk, MD bulk, deformed bulk etc
   power_mcd=0.05d0           !exponent used for the grid of selction of kernel.
   np_kernel_ref=1000         !number of points asked from the reference classes
   np_kernel_full=4000        !number of points asked from the whole database
   kernel_dump=3              !set 3 for the selection by CUR
   
   !Kernel settings
   kernel_type=4              !set 4 for polynomial kernel.
   kernel_power=4             !order of polynomial kernel
   length_kernel=0.05         !hyperparameter, test more!
   sigma_kernel=0.d0          !hyperparameter, set 0 in milady
   
   &end

Run it on a few MPI ranks, for example ``mpirun -np 6 milady_main.exe > OUT``.
The three phases come one after the other in the output, each under its
banner, and the memory of a rank is given after each phase has released
its arrays:

.. code-block:: none

   ML: kernel fit in one run, phase 1 of 3: linear fit (bso4_snap1_params.pot)
   ML: memory after the linear fit (released)  max over ranks: VmRSS     0.16 GB   peak VmHWM     0.19 GB
   ML: kernel fit in one run, phase 2 of 3: selection of the sparse points (kernel_dump = 3, kernel_matrix.dat)
   ML: memory after the selection (released)   max over ranks: VmRSS     0.15 GB   peak VmHWM     0.19 GB
   ML: kernel fit in one run, phase 3 of 3: kernel fit

The log starts with an estimate of the memory that each phase needs per MPI
rank and ends with the peak that was measured (lines ``ML memory:``). The
file ``OUT`` of the example was made with 6 MPI ranks: 3424 sparse points are
kept of the 5000 asked, and the largest rank needs 5.6 GB, because this input
solves without ScaLAPACK; the same lines give the estimate with
``scalapack_driver=.true.`` and ``procs_per_file=1``, 2.0 GB
(:ref:`Parallel runs and memory<sec:kernel_memory>`).

Three options change the phases of the run (:ref:`One run<sec:kernel_one_run>`):

-  ``kernel_sparse_points_only=.true.``: the run stops after the
   selection of the sparse points;

-  ``kernel_sparse_points_read=.true.``: the run reads the sparse points
   of an existing ``kernel_matrix.dat`` and goes to the kernel fit;

-  ``kernel_linear_fit=.false.``: no LML fit before the selection.

To let ``MILADY`` choose the two penalties of the fit on held-out
configurations, add the three lines of
:ref:`What to use for the fit<sec:kernel_fit>`.
