
.. _`sec:kernel`:

Kernels
=================



A kernel potential adds to the linear model of the descriptor a linear combination of kernel
features of the same descriptor. With :math:`\mathbf{D}_a` the descriptor of the atom :math:`a`,
:math:`\mu_a` its species and :math:`\varphi_k` the :math:`M` features of the kernel (one per
sparse point, or random features), the energy is

.. math::
   :label: kMODEL

   E = \sum_a \left[ w_0 + \mathbf{w}_D \cdot \mathbf{D}_a + \sum_{k=1}^{M} A_{\mu_a k}\, \varphi_k(\mathbf{D}_a) \right]

The model is linear in its weights :math:`w_0`, :math:`\mathbf{w}_D` and :math:`\mathbf{A}`,
which are fitted on the energies, forces and stresses of the database. By default the kernel
weights do not depend on the species, :math:`A_{\mu k} = w_k`.

A kernel potential is made in one run, ``ml_type=1``, as in the :ref:`Examples<ex:kernel-poly>`.
The run has three phases (`One run`_):

#. a linear fit with the same descriptor;
#. the selection of the sparse points (its options are noted :math:`k_1` below). The random
   features (``kernel_type = 7``) do not need it;
#. the fit of the kernel weights (options noted :math:`k_2`).

This page describes, in this order: the run and its memory (`One run`_), the kernels
(`Kernels definitions`_), the files that a fit writes (`Files of a kernel potential`_), the
dependence of the kernel weights on the species (`Chemistry of the kernel`_), the fit
(`Fit of the kernel weights`_), the sparse points (`Selections of kernel sparse points`_,
`Choosing the sparse points`_) and the cost (`Parallel runs and memory`_).

.. note::

   **What to use**, from the tests of December 2026 on W, W-H-C, rMD17 ethanol and two
   high-entropy alloys, with the bispectrum SO4 and kACE descriptors:

   -  sparse points: CUR, ``kernel_dump = 3`` (`Choosing the sparse points`_);
   -  fit: ``kernel_fit = 'two_stage_joint'``, ``kernel_ridge_scaling = 'relative'`` and
      ``kernel_ridge_scan = 'spectral'``, which choose the two penalties of the fit on held-out
      configurations (`What to use for the fit`_);
   -  species: with a descriptor that holds one block per central species (ACE with
      ``ace_chem = 1``) keep ``kernel_chemistry = 'shared'``, or ``'diagonal'`` for a faster fit
      and a faster potential; with a descriptor that does not see the central atom (bispectrum
      SO4) use weights per species, ``'diagonal'`` or ``'multihead'``
      (`Chemistry of the kernel`_);
   -  ``kernel_type = 5``: keep the default ``kernel_epsilon = 0.1d0``;
   -  random features: scan ``length_kernel``.

.. _sec:kernel_one_run:

One run
^^^^^^^

Until December 2026 a kernel potential with sparse points took three runs in the same directory:
a linear fit (``ml_type=0``), the selection of the points (``ml_type=-2`` with
``write_kernel_matrix=.true.``) and the kernel fit (``ml_type=1``). The three runs exchanged two
small files and nothing else. A kernel fit now runs the same three phases one after the other,
with the same files:

.. list-table::
   :header-rows: 1
   :widths: 16 44 40

   * - phase
     - what it does and writes
     - large arrays, released before the next phase
   * - 1. linear fit
     - the fit of ``ml_type=0`` with the same descriptor: ``<desc>_snap1_params.pot``,
       ``lammps_<desc>_snap1_params.pot`` and the errors of the linear model
     - design matrix, :math:`(1 + D) \times N_\mathrm{obs}`
   * - 2. selection
     - the selection of the sparse points (`Selections of kernel sparse points`_):
       ``kernel_matrix.dat`` and the statistics files
     - descriptors of the atoms, :math:`8 D` bytes per atom, and a few :math:`D \times D`
       matrices
   * - 3. kernel fit
     - reads ``kernel_matrix.dat`` and fits the weights (`Fit of the kernel weights`_):
       ``<desc>_kernl_params.pot``, ``kernel.xml`` (`Files of a kernel potential`_)
     - design matrix, :math:`(1 + D + M) \times N_\mathrm{obs}`

One input file holds the options of the three phases: the model and the descriptor, the options
:math:`k_1` of the selection and the options :math:`k_2` of the kernel.

Each phase releases its large arrays before the next one starts, so the memory peak of the run
is the largest of the three phases, not their sum. The output gives the resident memory of a
rank after each release, and every fit, linear or kernel, starts with an estimate of the memory
per MPI rank, before anything is allocated, and ends with the peak that was measured:

.. code-block:: none

   ML memory: estimate per rank, in GB of 2**30 bytes: 16 ranks in 4 group(s) of 4 (procs_per_file)
   ML memory:   database: 2249 configurations (1721 train), 19521 atoms (15563 train), 40979 rows of the fit
   ML memory:   now (code, tables of the descriptor, MPI): 0.118 GB
   ML memory:   linear fit: design matrix 56 x 40979 (0.017 GB in all): build 0.007, gather 0.010, solve 0.007, test 0.008 GB
   ML memory:   selection: descriptors 55 x 1220 atoms on a rank, D x D matrices: 0.001 GB
   ML memory:   kernel fit: design matrix 2056 x 40979, 1 x at most 2000 kernel columns (0.628 GB in all): build 0.260, gather 0.355, solve 0.464, test 0.378 GB
   ML memory:   in build and test, the Jacobians of one configuration: 34 atoms on a rank, about 39 neighbours: 0.062 GB
   ML memory:   estimated peak per rank: 0.582 GB
   ML: kernel fit in one run, phase 1 of 3: linear fit (bso4_snap1_params.pot)
   ML: memory after the linear fit (released)  max over ranks: VmRSS     0.14 GB   peak VmHWM     0.15 GB
   ML: kernel fit in one run, phase 2 of 3: selection of the sparse points (kernel_dump = 3, kernel_matrix.dat)
   ML: memory after the selection (released)   max over ranks: VmRSS     0.14 GB   peak VmHWM     0.15 GB
   ML: kernel fit in one run, phase 3 of 3: kernel fit
   ML memory: kernel fit with the 1776 points selected (2000 asked): design matrix 1832 x 40979 (0.559 GB in all): build 0.232, gather 0.316, solve 0.421, test 0.337 GB per rank (0.464 estimated at the start); estimated peak of the run 0.539 GB
   ML memory: peak measured per rank (VmHWM, largest rank): 0.578 GB; estimated: 0.539 GB

The four numbers of a fit are its stages (`Parallel runs and memory`_). The number of sparse
points is known after the selection only: the first estimate takes the number of points asked
(``np_kernel_ref + np_kernel_full``), and a second line gives the kernel fit again with the
points that were kept.

.. note::

   The output of a kernel fit holds the errors of the linear fit first (phase 1), then those of
   the kernel fit (phase 3), each under the banner of its phase. The files ``train_*.out`` and
   ``test_*.out`` are those of the kernel fit.

.. option::  kernel_sparse_points_only (logical)

   If ``.true.``, the run stops after the selection: it leaves the linear potential and
   ``kernel_matrix.dat``, and no kernel potential. For several kernel fits on the same sparse
   points: one run with this option, then the fits with ``kernel_sparse_points_read=.true.``.

   Default ``kernel_sparse_points_only = .false.``

.. option::  kernel_sparse_points_read (logical)

   If ``.true.``, the phases 1 and 2 are skipped and the sparse points of ``kernel_matrix.dat``
   are read. ``MILADY`` stops with a message if the file is not in the run directory or was
   written for another descriptor.

   Default ``kernel_sparse_points_read = .false.``

.. option::  kernel_linear_fit (logical)

   If ``.false.``, the run has no phase 1. The option is not followed when the selection needs
   the potential of the linear fit (``kernel_dump=5``, or ``kernel_chemistry = 'low_rank'`` with
   ``kernel_chem_projection = 'preconditioned_target_svd'``) and ``kernel_linear_pot`` is not
   given.

   Default ``kernel_linear_fit = .true.``

.. note::

   ``ml_type=-2`` with ``write_kernel_matrix=.true.`` still runs the selection alone, as before.
   An input file of the former third run (``ml_type=1``) now selects the points again with the
   :math:`k_1` options that it holds: add ``kernel_sparse_points_read=.true.`` to keep the points
   of an existing ``kernel_matrix.dat``.

Kernels definitions
^^^^^^^^^^^^^^^^^^^

.. option::  kernel_type (integer),

   :math:`k_2` option. :math:`\mathbf{D}^{s,a}` is the descriptor of the atom,
   :math:`\mathbf{x}^m` a sparse point, :math:`\sigma` is ``sigma_kernel``,
   :math:`l` is ``length_kernel`` and :math:`p` is ``kernel_power``.

   -  ``kernel_type = 1`` Square-exponential kernel

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  =  \sigma^2 \exp{-\frac{|\mathbf{D}^{s,a} - \mathbf{x}^m |^2}{2l^2}}
         :label: kSE       

      the values to define are :math:`\sigma` and :math:`l`. The sparse points
      are used as they were selected.

   -  ``kernel_type = 4`` Polynomial kernel, normalised

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  =  \frac{f(\mathbf{D}^{s,a}, \mathbf{x}^m)}{\sqrt{f(\mathbf{D}^{s,a}, \mathbf{D}^{s,a})\, f(\mathbf{x}^m, \mathbf{x}^m)}}, \qquad
         f(\mathbf{x}, \mathbf{y}) = \left(\sigma^2 + \frac{\mathbf{x} \cdot  \mathbf{y} }{2l^2}  \right)^p
         :label: kPO

      the values to define are :math:`\sigma`, :math:`l` and :math:`p`.

   -  ``kernel_type = 5`` Polynomial kernel scaled, regularized

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  =  \sigma^2 \left( \frac{\mathbf{D}^{s,a} \cdot \mathbf{x}^m }{\sqrt{|\mathbf{D}^{s,a}|^2 + \varepsilon^2}\, |\mathbf{x}^m|}  \right)^p
         :label: kPOs

      the values to define are :math:`\sigma`, :math:`p` and :math:`\varepsilon`
      (``kernel_epsilon``). With :math:`\varepsilon > 0` (the default since
      2026-12-21) the kernel is smooth everywhere and zero at
      :math:`\mathbf{D}^{s,a} = 0`. With :math:`\varepsilon = 0` it is the
      former kernel, which depends on the direction of the descriptor only and
      is taken as zero where :math:`\mathbf{D}^{s,a} = 0`: with ACE, whose
      descriptor goes to zero along a fixed direction when an atom loses its
      last neighbour, the energy then jumps at the cut-off.

      With :math:`p = 2` the kernel part of the energy of an atom is a quadratic
      form, :math:`\sigma^2\, \mathbf{D}^{\mathsf T} \mathbf{P}\, \mathbf{D}/(|\mathbf{D}|^2+\varepsilon^2)`
      with :math:`\mathbf{P} = \sum_m w_m\, \mathbf{x}^m \mathbf{x}^{m\,\mathsf T}/|\mathbf{x}^m|^2`,
      exact whatever the number of sparse points: ``MILADY`` writes
      :math:`\mathbf{P}` and no point (see `Files of a kernel potential`_).

      For the two polynomial kernels each sparse point is centred and scaled:
      the mean of the selected points is subtracted and the result is divided
      by their standard deviation, component by component.

   -  ``kernel_type = 7`` **Random features**. No sparse point is needed: the
      descriptor is mapped on :math:`F =` ``np_kernel_full`` features
      :math:`\varphi_i`, drawn at the beginning of the fit, and the kernel is
      their inner product

      .. math::
         \tilde{k}(\mathbf{D}, \mathbf{D}')  \approx  \sum_{i=1}^{F} \varphi_i(\mathbf{D})\, \varphi_i(\mathbf{D}')
         :label: kRFFdot

      The features are chosen by ``kernel_random_type`` (see below): random
      Fourier features, with isotropic frequencies or with the covariance of the
      database, or products of random projections.

   | Default ``kernel_type = 4``

   .. note::

      Since 2026-12-21 the three kernels with random features are one kernel.
      ``kernel_type = 44`` is now ``kernel_type = 7`` with
      ``kernel_random_type = 3``, and ``kernel_type = 66`` is ``kernel_type = 7``
      with ``kernel_random_type = 2``. The Mahalanobis kernel
      (``kernel_type = 6``) is removed. ``MILADY`` stops with a message on the
      three former values, and the script ``tools/convert_kernel_input.py`` of
      the repository rewrites an input file.

.. option::  kernel_random_type (integer)

   :math:`k_2` option. The random features of ``kernel_type = 7``, with
   :math:`F =` ``np_kernel_full``:

   -  ``kernel_random_type = 1`` Random Fourier features

      .. math::
         \varphi_i(\mathbf{D}) = \sigma \sqrt{\frac{2}{F}} \cos\left( \boldsymbol{\omega}_i \cdot \mathbf{D} + b_i \right) , \quad i = 1, \ldots, F
         :label: kRFF

      with phases :math:`b_i` uniform on :math:`[0, 2\pi]` and frequencies
      :math:`\boldsymbol{\omega}_i = \boldsymbol{\xi}_i / (l \sqrt{2})`, the
      components of :math:`\boldsymbol{\xi}_i` being drawn independently from
      the law ``krff_type``. With Gaussian frequencies :math:numref:`kRFFdot`
      approaches :math:`\sigma^2 \exp(-|\mathbf{D} - \mathbf{D}'|^2 / 4 l^2)`:
      the square-exponential kernel :math:numref:`kSE` of length
      :math:`l \sqrt{2}`.

   -  ``kernel_random_type = 2`` Random Fourier features :math:numref:`kRFF`
      whose frequencies follow the covariance :math:`\Sigma` of the descriptors
      of the database,
      :math:`\boldsymbol{\omega}_i \sim \mathcal{N}(\mathbf{0}, \Sigma^{-1} / 2 l^2)`.
      The kernel approached is the square-exponential kernel in the Mahalanobis
      distance,
      :math:`\sigma^2 \exp\left(-(\mathbf{D} - \mathbf{D}')^\top \Sigma^{-1} (\mathbf{D} - \mathbf{D}') / 4 l^2\right)`.
      One more pass over the database builds :math:`\Sigma`, which must be well
      conditioned: with a nearly singular covariance the frequencies become
      huge and the features follow the rounding of the descriptor.

   -  ``kernel_random_type = 3`` Products of random projections

      .. math::
         \varphi_i(\mathbf{D}) = \frac{1}{\sqrt{F}} \prod_{j=1}^{n} \boldsymbol{\omega}_{i,j} \cdot \mathbf{D}
         :label: kRPO

      with :math:`n =` ``np_omega`` and every component of every
      :math:`\boldsymbol{\omega}_{i,j}` equal to :math:`+1` or :math:`-1` with
      probability 1/2. :math:numref:`kRFFdot` approaches the polynomial kernel
      :math:`(\mathbf{D} \cdot \mathbf{D}')^n`.

   Default ``kernel_random_type = 1``

   The two families of Fourier features read ``length_kernel`` in the same way:
   with :math:`\Sigma = 1` they are the same kernel. (Before 2026-12-21 the
   frequencies of the former ``kernel_type = 66`` were divided by
   :math:`\sqrt{l}`: the same fit now needs the length :math:`\sqrt{l/2}`.)
   The draws use the random generator of the compiler, without a seed: they are
   the same from one run to the next and differ from one compiler to another.

.. option::  length_kernel (real)

   :math:`k_2` option. It defines :math:`l` of Eqs. :math:numref:`kSE` and
   :math:numref:`kPO`, and the width of the frequencies of the Fourier features
   :math:numref:`kRFF`.

   Default ``length_kernel = 0.7071d0`` (:math:`1/\sqrt{2}`)

.. option::  sigma_kernel (real)

   :math:`k_2` option. It defines :math:`\sigma` of Eqs. :math:numref:`kSE`,
   :math:numref:`kPO`, :math:numref:`kPOs` and :math:numref:`kRFF`.
   In ``Milady`` for the polynomial kernel :math:numref:`kPO` the optimal value is 0.d0. 

   Default ``sigma_kernel = 0.d0``

   .. warning::

     ``sigma_kernel`` multiplies the features of the square-exponential kernel, of the scaled
     polynomial kernel and of the random Fourier features: with ``sigma_kernel = 0.d0`` they
     are all zero. ``MILADY`` stops with a message in that case (since 2026-12-21).

.. option::  kernel_power (real)

   :math:`k_2` option. It defines :math:`p` of Eqs. :math:numref:`kPO` and
   :math:numref:`kPOs` (usually ``kernel_power = 4`` is a reasonable value for
   :math:numref:`kPO`, at least on what we tested: Fe, W, some HEA and aspirin).

   Default ``kernel_power = 2.d0``

.. option::  kernel_epsilon (real)

   :math:`k_2` option, ``kernel_type = 5`` only. It defines :math:`\varepsilon` of
   Eq. :math:numref:`kPOs` relative to the size of the descriptors:
   :math:`\varepsilon = \eta \times` median of :math:`|\mathbf{D}|` over the
   training atoms, with :math:`\eta` = ``kernel_epsilon``. The selection of the
   sparse points (the second phase of the run) computes the median and writes it in
   ``kernel_matrix.dat``; the log of the fit gives :math:`\eta`, the median and
   :math:`\varepsilon`. ``kernel_epsilon = 0.d0`` gives the former kernel, bit
   for bit, with a warning; a negative value stops ``MILADY``.

   :math:`\varepsilon` matters only where :math:`|\mathbf{D}| \lesssim \varepsilon`:
   with ACE, an atom whose last neighbours are near the cut-off. The smaller
   :math:`\eta`, the closer to the cut-off the kernel turns off, and the steeper.
   On a W ACE fit (:math:`p = 3`), a W–W pair leaving the cut-off feels at most
   411, 99, 3.1, 0.60 and 0.25 eV/Å over the last 0.5 Å for :math:`\eta` =
   0.001, 0.01, 0.05, 0.1 and 0.3, while the training errors stay within
   0.1 % of those of :math:`\varepsilon = 0` up to :math:`\eta = 0.1`. With BSO4,
   whose descriptor never vanishes (the self term), :math:`\eta` changes almost
   nothing.

   Default ``kernel_epsilon = 0.1d0``

.. option::  np_omega (integer)

   :math:`k_2` option. The number :math:`n` of factors of each feature of
   ``kernel_random_type = 3``, Eq. :math:numref:`kRPO`: the degree of the
   polynomial kernel that the features approach. The number of features
   :math:`F` of every random kernel is ``np_kernel_full``.

   Default ``np_omega = 4``

.. option::  krff_type (integer)

   :math:`k_2` option. The law of the components of :math:`\boldsymbol{\xi}_i`
   for ``kernel_random_type = 1``:

   -  ``krff_type = 1`` Gaussian,
   -  ``krff_type = 2`` Cauchy,
   -  ``krff_type = 3`` Laplace.

   ``kernel_random_type = 2`` is Gaussian only.

   Default ``krff_type = 1``

Files of a kernel potential
^^^^^^^^^^^^^^^^^^^^^^^^^^^

A kernel fit (``ml_type=1``) writes, besides the files of a linear fit and the files of a scan of
the penalties (`Diagnostics and files`_):

-  ``lammps_<descriptor>_kernl_params.pot``: the header and the weights (linear
   weights, the block of the 2-body kernel and of the ZBL if any, kernel
   weights);
-  ``kernel.xml``: the basis of the kernel, that is everything its formula uses
   besides the weights. It is a list of named blocks of numbers: the sparse
   points as the kernel uses them (or the random frequencies and phases, or the
   factors of the products), ``sigma_kernel``, ``length_kernel``,
   ``kernel_power``, and the factor that multiplies every feature. With
   ``kernel_type = 5`` it also holds :math:`\varepsilon`, ``kernel_epsilon`` and
   the median of :math:`|\mathbf{D}|` (``MILADY-LAMMPS`` evaluates with
   :math:`\varepsilon` and prints the three when it reads the file), and with
   ``kernel_power = 2.d0`` the matrix :math:`\mathbf{P}` of Eq. :math:numref:`kPOs`
   in place of the sparse points.

Both files, together with ``cutoff_params.xml`` (and the files of the
descriptor), go to the directory of the ``MILADY-LAMMPS`` run. One
``kernel.xml`` serves all the ``.pot`` of a scan of the regularisation, except
with ``kernel_type = 5`` and ``kernel_power = 2.d0``: :math:`\mathbf{P}` holds
the weights, and each ``.pot`` has its own ``<name of the .pot>.kernel.xml``,
which ``MILADY-LAMMPS`` reads before ``kernel.xml``.

.. note::

   Before 2026-12-21 the kernel basis followed the weights in the ``.pot``.
   ``MILADY-LAMMPS`` still reads those potentials, and its script
   ``scripts/kernel_pot_to_xml.py`` converts them. A kernel potential written
   since that date needs a ``MILADY-LAMMPS`` of the same date or later: an older
   one stops with a message about the number of details in the ``.pot``.

Chemistry of the kernel
^^^^^^^^^^^^^^^^^^^^^^^

By default the kernel does not know the species: one vector of kernel weights
serves every atom, and the chemistry of the model is that of the descriptor.
Since 2026-12-22 the kernel weights can depend on the species :math:`\mu_a` of
the atom :math:`a`:

.. math::
   :label: kCHEM

   E_a = E^{\rm lin}_a + \sum_{k=1}^{M} A_{\mu_a k}\, \varphi_k(\mathbf{D}_a)

with :math:`\varphi_k` the :math:`M` features of the kernel (one per sparse
point, or the random features) and :math:`S` the number of species. The fit
stays linear: the kernel block of the design matrix has one column per weight
(`Fit of the kernel weights`_).

.. option::  kernel_chemistry (character)

   :math:`k_1` and :math:`k_2` option. The matrix :math:`\mathbf{A}` of
   Eq. :math:numref:`kCHEM`:

   -  ``kernel_chemistry = 'shared'``: :math:`A_{\mu k} = w_k`, one weight per
      feature. The kernel of the previous sections, unchanged.

   -  ``kernel_chemistry = 'diagonal'``: :math:`A_{\mu k} = w_k` if the sparse
      point :math:`k` was taken from an atom of species :math:`\mu`, zero
      otherwise. An atom sees the sparse points of its own species only. Each
      species has its own centring and scaling of the points and, with
      ``kernel_type = 5``, its own :math:`\varepsilon`. It needs sparse points
      (``kernel_type`` 1, 4 or 5).

   -  ``kernel_chemistry = 'multihead'``: :math:`A_{\mu k} = w_{\mu k}`, one
      weight vector per species on the same features: :math:`S M` kernel
      weights. The form for the random features.

   -  ``kernel_chemistry = 'low_rank'``:
      :math:`A_{\mu k} = \sum_{q=1}^{Q} U_{\mu q} B_{q k}`, with
      :math:`\mathbf{U}` fixed before the fit (``kernel_chem_projection``) and
      :math:`Q` = ``kernel_chem_rank``: :math:`Q M` kernel weights. With
      :math:`Q = 1` it is ``'shared'``, with :math:`Q = S` it is
      ``'multihead'``.

   ``'shared'``, ``'diagonal'`` and ``'multihead'`` are meant for a few species
   (up to 4 or 5); ``'low_rank'`` is the form for many species.

   With a descriptor that holds one block per central species (ACE with
   ``ace_chem = 1``), an atom already uses the sparse points of its species
   only: ``'diagonal'`` is then the same model, evaluated on the points and on
   the block of the species, hence faster in ``MILADY-LAMMPS``. With a
   descriptor that does not see the central atom (bispectrum SO4),
   ``'diagonal'`` and ``'multihead'`` are new models: the kernel part of the
   energy of an atom depends on its species.

   Default ``kernel_chemistry = 'shared'``

.. option::  kernel_chem_rank (integer)

   :math:`k_2` option, ``kernel_chemistry = 'low_rank'``. The number :math:`Q`
   of weight vectors shared by the species, at most the number of species.

   Default ``kernel_chem_rank = 0``: the smaller of the number of species and 4

.. option::  kernel_chem_projection (character)

   :math:`k_1` and :math:`k_2` option, ``kernel_chemistry = 'low_rank'``. Where
   the chemical directions come from. :math:`\mathbf{U}` always starts with the
   constant vector; its other columns are the directions below,
   orthonormalised in their order.

   -  ``kernel_chem_projection = 'preconditioned_target_svd'``: computed by the
      selection of the sparse points and written to
      ``kernel_chem_basis.dat``, which the fit reads. With :math:`\mathbf{X}_\mu`
      the kernel features summed over the atoms of species :math:`\mu` of each
      configuration and :math:`\mathbf{r}` the residual of the energies after
      the linear fit, the directions are the left singular vectors of
      :math:`\mathbf{G}_c^{-1/2}\, \mathbf{H}\, \mathbf{G}_k^{-1/2}`, with
      :math:`H_{\mu k} = (\mathbf{X}_\mu^T \mathbf{r})_k`,
      :math:`(G_c)_{\mu\nu} = \mathrm{Tr}(\mathbf{X}_\mu^T \mathbf{X}_\nu)` and
      :math:`\mathbf{G}_k = \sum_\mu \mathbf{X}_\mu^T \mathbf{X}_\mu`. The
      selection needs the potential of the linear fit
      (``kernel_linear_pot``, by default the ``<descriptor>_snap1_params.pot`` that
      the first phase of the run writes: the run then makes this linear fit whatever
      ``kernel_linear_fit`` says). It needs sparse points.

   -  ``kernel_chem_projection = 'regression_svd'``: the left singular vectors
      of the weights :math:`\mathbf{A}` of a former fit made with
      ``kernel_chemistry = 'multihead'`` (its file ``kernel_chem_weights.dat``,
      or ``kernel_chem_file``).

   -  ``kernel_chem_projection = 'properties'``: the principal components of
      four properties of the elements (period, position in the period,
      covalent radius, ionization energy). No file is needed.

   -  ``kernel_chem_projection = 'file'``: columns read from
      ``kernel_chem_file`` (first line: number of species and number of
      columns; then one row per species).

   Default ``kernel_chem_projection = 'preconditioned_target_svd'``

.. option::  kernel_chem_file (character)

   :math:`k_2` option. The file read by ``kernel_chem_projection``.

   Default ``kernel_chem_file = ''``: the default name of each projection

.. option::  kernel_chem_share (character)

   :math:`k_1` option. The share of the sparse points of each species, one
   number per species in the order of ``chemical_elements``, for instance
   ``kernel_chem_share = "0.25 0.25 0.5"``. The selection of ``kernel_dump`` is
   then made species by species: a species receives its share of
   ``np_kernel_ref`` among its atoms of ``classes_for_mcd`` and its share of
   ``np_kernel_full`` among all its atoms.

   Default ``kernel_chem_share = ''``: one selection for all the species; each
   species gets the points that fall on its atoms

The selection writes the species of the atom of each sparse point and the
median of :math:`|\mathbf{D}|` of each species in ``kernel_matrix.dat``. A fit
with a ``kernel_chemistry`` other than ``'shared'`` writes a ``kernel.xml``
that carries them (version 2 of its layout), for ``'multihead'`` and
``'low_rank'`` the weights :math:`A_{\mu k}` of every species in the ``.pot``
of ``MILADY-LAMMPS``, and the file ``kernel_chem_weights.dat``. Such a
potential needs a ``MILADY-LAMMPS`` of 2026-12-22 or later: an older one stops
with a message about the version of ``kernel.xml``.

.. _sec:kernel_fit:

Fit of the kernel weights
^^^^^^^^^^^^^^^^^^^^^^^^^

The fit is a ridge regression on the rows of the database: one row per energy, per force
component and per stress component of the training configurations, weighted by the weights
:math:`\Omega` of ``db_model.in``. The design matrix has two blocks of columns:

-  the linear block :math:`\Phi_L`: the intercept, the descriptor and, if any, the 2-body block
   (:math:`p_L` columns, weights :math:`\mathbf{w}_L`);
-  the kernel block :math:`\Phi_K`: the kernel features (:math:`p_K` columns, weights
   :math:`\mathbf{b}`; :math:`p_K = M` for ``kernel_chemistry = 'shared'``).

:math:`P = p_L + p_K` is the number of parameters. The potential files do not depend on the way
the weights are fitted: every option of this section gives the same ``.pot`` and ``kernel.xml``
layout, and ``MILADY-LAMMPS`` is not concerned.

One objective, two penalties
""""""""""""""""""""""""""""

Every fit minimizes one objective with one penalty per block, for the two blocks together or one
after the other. Each weighted block is divided by a scale and its weights are multiplied by it,

.. math::
   :label: kSCALED

   \bar\Phi_L = \frac{\Omega^{1/2}\Phi_L}{a_L},\quad
   \bar\Phi_K = \frac{\Omega^{1/2}\Phi_K}{a_K},\quad
   \bar{\mathbf{y}} = \Omega^{1/2}\mathbf{y},\quad
   \bar{\mathbf{w}}_L = a_L\, \mathbf{w}_L,\quad
   \bar{\mathbf{b}} = a_K\, \mathbf{b}

and the objective is

.. math::
   :label: kFIT

   J = \left\| \bar{\mathbf{y}} - \bar\Phi_L \bar{\mathbf{w}}_L - \bar\Phi_K \bar{\mathbf{b}} \right\|^2
       + \eta_L^2\, \| \bar{\mathbf{w}}_L \|^2 + \eta_K^2\, \| \bar{\mathbf{b}} \|^2

:math:`\eta_L` and :math:`\eta_K` are the penalties of the scaled blocks; in the units of the
weights of the potential they are :math:`\eta_L a_L` and :math:`\eta_K a_K`. Two options choose
the fit: ``kernel_ridge_scaling`` sets the scales and the options that give the penalties, and
``kernel_fit`` sets the way :math:`J` is minimized. Their defaults are the fit of ``MILADY``
before 2026-12-23, called the former fit below.

.. list-table:: The three values of ``kernel_ridge_scaling``. :math:`\lambda` is ``lambda_krr``.
   :header-rows: 1
   :widths: 18 14 30 38

   * - value
     - :math:`a_L`, :math:`a_K`
     - :math:`\eta_L`, :math:`\eta_K`
     - penalty on :math:`\mathbf{w}_L` and :math:`\mathbf{b}`
   * - ``'legacy'`` (default)
     - 1, 1
     - :math:`\sqrt{\lambda}`, :math:`\lambda`
     - :math:`\lambda \|\mathbf{w}_L\|^2 + \lambda^2 \|\mathbf{b}\|^2`
   * - ``'absolute'``
     - 1, 1
     - ``lambda_linear``, ``lambda_kernel``
     - :math:`\eta_L^2 \|\mathbf{w}_L\|^2 + \eta_K^2 \|\mathbf{b}\|^2`
   * - ``'relative'``
     - Eq. :math:numref:`kARMS`
     - ``lambda_linear``, ``lambda_kernel``
     - :math:`(\eta_L a_L)^2 \|\mathbf{w}_L\|^2 + (\eta_K a_K)^2 \|\mathbf{b}\|^2`

**The former fit: one key for the two penalties.** The scales are 1 and one option,
``lambda_krr``, gives both penalties: :math:`\eta_L^2 = \lambda` and :math:`\eta_K = \lambda`.
The blocks are fitted one after the other. Stage 1 fits the linear block alone on the targets,

.. math::
   :label: kSTAGE1

   \left( \Phi_L^\top \Omega\, \Phi_L + \lambda\, \mathbf{I} \right) \mathbf{w}_L = \Phi_L^\top \Omega\, \mathbf{y}

and stage 2 fits the kernel weights on the residual
:math:`\mathbf{r} = \mathbf{y} - \Phi_L \mathbf{w}_L`, the linear weights being kept:

.. math::
   :label: kSTAGE2

   \mathbf{b} = \arg\min_{\mathbf{b}}\ \left\| \Omega^{1/2} (\mathbf{r} - \Phi_K \mathbf{b}) \right\|^2 + \lambda^2 \|\mathbf{b}\|^2

**What a penalty does.** With :math:`s_i` and :math:`t_i` the singular values of
:math:`\bar\Phi_L` and :math:`\bar\Phi_K`, the two stages multiply the components of the targets
along the singular vectors by

.. math::
   :label: kFILTER

   \frac{s_i}{s_i^2 + \eta_L^2} \quad \text{(linear block)}, \qquad
   \frac{t_i}{t_i^2 + \eta_K^2} \quad \text{(kernel block)}

A penalty damps the directions of its block whose singular value is below it. In the former fit
``lambda_krr`` is therefore a threshold on :math:`s_i^2` in stage 1 and on :math:`t_i` in stage
2, with three consequences:

-  stage 1 depends on the scale of the descriptor, since :math:`s_i^2` grows as
   :math:`|\mathbf{D}|^2`. On a W-H-C database the median of :math:`|\mathbf{D}|` is
   :math:`1.05 \times 10^4` for the bispectrum SO4 and 1.22 for kACE: ``lambda_krr = 1.d-3``
   leaves the linear fit of the first unchanged to five digits and removes linear directions of
   the second, which the kernel cannot give back since :math:`\mathbf{w}_L` is kept. With kACE
   keep ``lambda_krr`` at ``1.d-6`` or below;
-  in stage 2 only :math:`\lambda/\sigma^2` matters for the kernels that ``sigma_kernel``
   multiplies: ``sigma_kernel`` is not an independent parameter of the former fit;
-  the two blocks receive :math:`\lambda` and :math:`\lambda^2`, two scales from one option, and
   the linear weights never see the kernel.

**One key per block, relative to its columns.** ``'absolute'`` keeps the scales at 1 and reads
the two penalties from their own options. ``'relative'`` also divides each block by the
root-mean-square norm of its columns,

.. math::
   :label: kARMS

   a_L = \frac{\| \Omega^{1/2} \Phi_L \|_F}{\sqrt{p_L}}, \qquad
   a_K = \frac{\| \Omega^{1/2} \Phi_K \|_F}{\sqrt{p_K}}

The singular values of each scaled block then have a root mean square of 1, and :math:`\eta` is a
threshold relative to them: the same value means the same thing for two descriptors or two
kernels, and multiplying the descriptor or ``sigma_kernel`` by a factor changes nothing in the
predictions. The two scales differ by orders of magnitude: :math:`a_L = 1.6 \times 10^7` and
:math:`a_K = 6.2 \times 10^3` on a W database with the bispectrum SO4, 805 and 1279 on W-H-C with
kACE. The log of the fit prints them.

Three strategies
""""""""""""""""

``kernel_fit`` sets the way :math:`J` is minimized.

-  ``'sequential'``: the two stages above with the penalties of :math:`J`,

   .. math::
      :label: kSEQ

      \bar{\mathbf{w}}_L = \arg\min_{\mathbf{w}}\ \| \bar{\mathbf{y}} - \bar\Phi_L \mathbf{w} \|^2 + \eta_L^2 \|\mathbf{w}\|^2, \qquad
      \bar{\mathbf{b}} = \arg\min_{\mathbf{b}}\ \| \bar{\mathbf{y}} - \bar\Phi_L \bar{\mathbf{w}}_L - \bar\Phi_K \mathbf{b} \|^2 + \eta_K^2 \|\mathbf{b}\|^2

   It is not the minimum of :math:`J`: the linear weights are fitted as if there were no kernel.

-  ``'one_stage_joint'``: the minimum of :math:`J`, as one least-squares problem,

   .. math::
      :label: kONE

      \begin{bmatrix} \bar\Phi_L & \bar\Phi_K \\ \eta_L \mathbf{I} & \mathbf{0} \\ \mathbf{0} & \eta_K \mathbf{I} \end{bmatrix}
      \begin{bmatrix} \bar{\mathbf{w}}_L \\ \bar{\mathbf{b}} \end{bmatrix} \simeq
      \begin{bmatrix} \bar{\mathbf{y}} \\ \mathbf{0} \\ \mathbf{0} \end{bmatrix}

-  ``'two_stage_joint'``: the same minimum, by elimination of the linear weights. With the QR
   factorization of the regularized linear block applied to the rest,

   .. math::
      :label: kTWOQR

      \begin{bmatrix} \bar\Phi_L \\ \eta_L \mathbf{I} \end{bmatrix} = \mathbf{Q}_s \begin{bmatrix} \mathbf{R}_s \\ \mathbf{0} \end{bmatrix}, \qquad
      \mathbf{Q}_s^\top \begin{bmatrix} \bar\Phi_K \\ \mathbf{0} \end{bmatrix} = \begin{bmatrix} \tilde\Phi_1 \\ \tilde\Phi_2 \end{bmatrix}, \qquad
      \mathbf{Q}_s^\top \begin{bmatrix} \bar{\mathbf{y}} \\ \mathbf{0} \end{bmatrix} = \begin{bmatrix} \tilde{\mathbf{y}}_1 \\ \tilde{\mathbf{y}}_2 \end{bmatrix}

   the kernel weights solve a ridge problem on what the linear block does not explain, and the
   linear weights follow:

   .. math::
      :label: kTWO

      \begin{bmatrix} \tilde\Phi_2 \\ \eta_K \mathbf{I} \end{bmatrix} \bar{\mathbf{b}} \simeq \begin{bmatrix} \tilde{\mathbf{y}}_2 \\ \mathbf{0} \end{bmatrix}, \qquad
      \mathbf{R}_s\, \bar{\mathbf{w}}_L = \tilde{\mathbf{y}}_1 - \tilde\Phi_1 \bar{\mathbf{b}}

   Unlike ``'sequential'``, the kernel is fitted on its columns with their linear part removed,
   and the linear weights are corrected for the kernel.

The two joint strategies give the same weights (within :math:`10^{-10}` on a W fit);
``'two_stage_joint'`` scans :math:`\eta_K` cheaply. With ``'legacy'``, ``'sequential'`` is the
former fit, Eqs. :math:numref:`kSTAGE1` and :math:numref:`kSTAGE2`.

How it is computed
""""""""""""""""""

With the default options the code of the former fit runs, bit for bit. Any other value of
``kernel_fit``, ``kernel_ridge_scaling`` or ``kernel_ridge_scan`` calls the code of 2026-12-23,
which reads the rows once: an LQ factorization of the weighted, scaled design matrix
(ScaLAPACK) gives one triangular factor :math:`\mathbf{R}` of size :math:`(P+1) \times (P+1)`,

.. math::
   :label: kRFAC

   \mathbf{R}^\top \mathbf{R} = [\bar\Phi_L\ \ \bar\Phi_K\ \ \bar{\mathbf{y}}]^\top [\bar\Phi_L\ \ \bar\Phi_K\ \ \bar{\mathbf{y}}]

Every problem above keeps its solution when the rows are replaced by the :math:`P + 1` rows of
:math:`\mathbf{R}`: after one pass over the database each solve costs :math:`O(P^3)`, whatever
the number of rows, and no normal equation is formed. This code needs the ScaLAPACK path and
sets ``scalapack_driver = .true.`` itself, with a line in the log. It stops with a message if
``mld_regularization_type = 1`` (the former scan of ``lambda_krr``: use ``kernel_ridge_scan``)
or ``mld_fit_type = 5`` or ``6`` is asked with it.

The scan of the penalties
"""""""""""""""""""""""""

With ``kernel_ridge_scan`` other than ``'none'`` the two penalties are chosen by the run:

#. **The grid** is logarithmic. ``kernel_ridge_grid = 'independent'``: ``lambda_linear_number``
   values of :math:`\eta_L` between ``lambda_linear_min`` and ``lambda_linear_max``, times
   ``lambda_kernel_number`` values of :math:`\eta_K`. ``'fixed_ratio'``: the values of
   :math:`\eta_L`, and :math:`\eta_K = \rho\, \eta_L` for each :math:`\rho` of
   ``lambda_ratio_list``.
#. **The held-out configurations.** A share ``kernel_ridge_validation`` of the training
   configurations is left out, drawn from their index: the same draw on any number of MPI ranks,
   all the rows of a configuration together. Every point of the grid is fitted on the other
   configurations and its errors are computed on both sets.
#. **The candidates.** A point whose condition number :math:`\kappa_L` or :math:`\kappa_K`
   (Eq. :math:numref:`kKAPPA`) exceeds ``kernel_ridge_kappa_max`` is not a candidate: there the
   weights lose their digits in double precision, the errors of the point change from one run to
   the next, and they can be the lowest of the grid by accident.
#. **The selection.** The candidate with the lowest ``kernel_ridge_select`` on the held-out
   configurations is kept, and refitted on all the training configurations.

``'spectral'`` computes the singular values and vectors once and obtains every point from the
filter factors of Eq. :math:numref:`kFILTER`: once for the whole grid with ``'sequential'``, once
per value of :math:`\eta_L` with ``'two_stage_joint'`` (any number of :math:`\eta_K`), once per
ratio with ``'one_stage_joint'``, which therefore needs ``kernel_ridge_grid = 'fixed_ratio'``.
``'direct'`` solves each point; it gives the same weights and serves as a check.

The log reports the selected point, the number of points that are not candidates, and a
selected point on the border of the grid (widen the range then).

Diagnostics and files
"""""""""""""""""""""

At the final penalties the log gives:

-  the effective number of parameters :math:`d_{\rm eff}`, the trace of the matrix that maps the
   targets on the predictions (:math:`\sum_i \sigma_i^2 / (\sigma_i^2 + \eta^2)` for one block):
   between 0 and :math:`P`;
-  the condition numbers of the regularized blocks,

   .. math::
      :label: kKAPPA

      \kappa = \sqrt{ \frac{\sigma_{\max}^2 + \eta^2}{\sigma_{\min}^2 + \eta^2} }

   :math:`\kappa_L` of the linear block and :math:`\kappa_K` of the kernel block (with
   ``'two_stage_joint'``, of the kernel block after the elimination; with ``'one_stage_joint'``,
   one number for the two blocks together). A warning is printed if one of them exceeds
   ``kernel_ridge_kappa_max``;
-  the difference between the weights of the spectral and of the direct solve, a check of the
   arithmetic.

Two files are written besides those of the former fit:

-  ``kernel_ridge_scan.dat`` (scan): one line per point of the grid with :math:`\eta_L`,
   :math:`\eta_K`, the penalties in the units of the weights, :math:`d_{\rm eff}`,
   :math:`\kappa_L`, :math:`\kappa_K`, the RMSE of the energies per atom, of the forces and of
   the stresses on the training and on the held-out configurations, and the two weighted losses;
   the last line gives the selected point. A value of -1 means not computed (a direct scan
   computes :math:`\kappa` for its candidates only) or no such row.
-  ``kernel_spectrum.dat`` (``kernel_write_spectrum``): the singular values at the final
   penalties.

Options of the fit
""""""""""""""""""

.. option::  kernel_fit (character)

   :math:`k_2` option. The strategy (`Three strategies`_): ``'sequential'``,
   ``'one_stage_joint'`` or ``'two_stage_joint'``.

   Default ``kernel_fit = 'sequential'``

.. option::  kernel_ridge_scaling (character)

   :math:`k_2` option. The scales and the penalties (`One objective, two penalties`_):
   ``'legacy'`` (``lambda_krr``), ``'absolute'`` or ``'relative'`` (``lambda_linear``,
   ``lambda_kernel``).

   Default ``kernel_ridge_scaling = 'legacy'``

.. option::  kernel_ridge_scan (character)

   :math:`k_2` option. ``'none'``: one fit at ``lambda_linear``, ``lambda_kernel`` (at
   ``lambda_krr`` with ``'legacy'``); ``'direct'``: one solve per point of the grid;
   ``'spectral'``: every point from one set of singular value decompositions
   (`The scan of the penalties`_). A scan needs ``'absolute'`` or ``'relative'``.

   Default ``kernel_ridge_scan = 'none'``

.. option::  kernel_ridge_grid (character)

   :math:`k_2` option. ``'independent'``: every :math:`\eta_L` with every :math:`\eta_K`;
   ``'fixed_ratio'``: :math:`\eta_K = \rho\, \eta_L` for each :math:`\rho` of
   ``lambda_ratio_list`` (or ``lambda_ratio``).

   Default ``kernel_ridge_grid = 'independent'``

.. option::  kernel_ridge_select (character)

   :math:`k_2` option. The criterion of the selection, computed on the held-out configurations:

   -  ``'force'``, ``'energy'``, ``'stress'``: the RMSE of the forces, of the energies per atom,
      of the stresses. ``'energy'`` alone gives up the forces;
   -  ``'balanced'``: the geometric mean of the three RMSE (of those present). It does not depend
      on the units or on the weights, and can trade the forces for the energy;
   -  ``'loss'``: the weighted loss of the fit,
      :math:`\left( \sum_m \omega_m r_m^2 / \sum_m \omega_m \right)^{1/2}`. It follows the
      weights of ``db_model.in``: a class weighted as a constraint decides it;
   -  ``'auto'``: ``'force'`` when the held-out configurations have force rows, ``'balanced'``
      otherwise.

   Default ``kernel_ridge_select = 'auto'``

.. option::  kernel_ridge_validation (real)

   :math:`k_2` option. Share of the training configurations held out during a scan, between 0
   and 1. With a few hundred configurations the default leaves a few tens of them: raise it, or
   check the selected point in ``kernel_ridge_scan.dat``.

   Default ``kernel_ridge_validation = 0.1d0``

.. option::  kernel_ridge_kappa_max (real)

   :math:`k_2` option. The largest condition number :math:`\kappa_L`, :math:`\kappa_K` of a
   candidate of the selection (Eq. :math:numref:`kKAPPA`). The defaults were measured on W-H-C,
   ethanol and a five-element alloy, with the bispectrum SO4 and kACE, by running each scan
   several times. The runs of a two-stage scan agree on the held-out errors of the candidates
   within :math:`6 \times 10^{-4}` with the bound at :math:`10^{12}`; they differ by up to 12 %
   with :math:`10^{13}` and by 80 % with :math:`10^{14}`. The runs of a sequential or of a
   one-stage scan agree within :math:`4 \times 10^{-5}` up to :math:`10^{14}`. ``MILADY`` stops
   with a message if no point of the grid is a candidate. ``kernel_ridge_kappa_max = 0.d0``
   removes the check.

   Default ``1.d12`` with ``kernel_fit = 'two_stage_joint'``, ``1.d14`` with ``'sequential'`` and
   ``'one_stage_joint'``

.. option::  lambda_linear, lambda_kernel (real)

   :math:`k_2` options. :math:`\eta_L` and :math:`\eta_K` of a fit without a scan
   (``'absolute'`` or ``'relative'``).

   Default ``1.d-4`` for both

.. option::  lambda_linear_min, lambda_linear_max, lambda_linear_number (real, real, integer)

   :math:`k_2` options. The grid of :math:`\eta_L`: ``lambda_linear_number`` values, logarithmic,
   from ``lambda_linear_min`` to ``lambda_linear_max``.

   Default ``1.d-12``, ``1.d0``, ``17``. Builds of the afternoon of 2026-12-23 had ``1.d-8``,
   too high for the W databases

.. option::  lambda_kernel_min, lambda_kernel_max, lambda_kernel_number (real, real, integer)

   :math:`k_2` options. The grid of :math:`\eta_K` with ``kernel_ridge_grid = 'independent'``.

   Default ``1.d-12``, ``1.d0``, ``17``

.. option::  lambda_ratio, lambda_ratio_list (real)

   :math:`k_2` options. The ratios :math:`\rho = \eta_K / \eta_L` of
   ``kernel_ridge_grid = 'fixed_ratio'``: one value, or a list of up to 64 values, which has
   precedence, for instance ``lambda_ratio_list = 1.d-2, 1.d-1, 1.d0, 1.d1, 1.d2``.

   Default ``lambda_ratio = 1.d0``, no list

.. option::  kernel_write_spectrum, kernel_write_effective_rank, kernel_write_condition_number (logical)

   :math:`k_2` options. The diagnostics at the final penalties (`Diagnostics and files`_).

   Default ``.true.``

.. option::  kernel_fit_engine (character)

   :math:`k_2` option. ``'auto'``: the code of the former fit for ``'sequential'`` with
   ``'legacy'`` and no scan, the code of 2026-12-23 otherwise; ``'new'``: the code of 2026-12-23
   always (the former objective, computed from :math:`\mathbf{R}`); ``'former'``: the code of
   the former fit, with those three values only.

   Default ``kernel_fit_engine = 'auto'``

What to use for the fit
"""""""""""""""""""""""

Add three lines to the input of the fit:

.. code-block:: fortran

   kernel_fit = 'two_stage_joint'       ! the two blocks together
   kernel_ridge_scaling = 'relative'    ! penalties relative to the columns of each block
   kernel_ridge_scan = 'spectral'       ! the two penalties chosen on held-out configurations

and leave the other options of this section at their defaults. ``lambda_krr`` is then not used.

Tests of December 2026, on the test configurations (energies in meV/atom, forces in eV/Å). The
former fit is the best of ``lambda_krr = 1.d-3``, ``1.d-6`` and ``1.d-9`` for each error, a choice
made on the test set; for the W database it is the ``lambda_krr = 1.d-8`` tuned by hand. HEA5 is
a five-element alloy; its energies are given without one class of distorted cells that every fit
extrapolates.

.. list-table:: Test RMSE of the former fit and of the fit with the three lines above
   :header-rows: 1
   :widths: 22 13 13 10 13 13 16

   * - database, descriptor
     - forces, former
     - forces, joint
     - change
     - energy, former
     - energy, joint
     - selected :math:`\eta_L`, :math:`\eta_K`
   * - W, BSO4
     - 0.1069
     - 0.1030
     - −3.6 %
     - 5.03
     - 5.04
     - 6e-12, 1e-12
   * - W-H-C, BSO4
     - 0.1237
     - 0.1171
     - −5.4 %
     - 7.82
     - 9.05
     - 6e-12, 6e-12
   * - ethanol, BSO4
     - 0.0983
     - 0.0832
     - −15.3 %
     - 2.24
     - 1.81
     - 3e-8, 1e-6
   * - HEA5, BSO4
     - 0.4612
     - 0.4341
     - −5.9 %
     - 40.2
     - 32.2
     - 1e-6, 2e-7
   * - W-H-C, kACE
     - 0.1404
     - 0.1326
     - −5.5 %
     - 9.64
     - 8.50
     - 6e-6, 3e-8
   * - ethanol, kACE
     - 0.0769
     - 0.0675
     - −12.2 %
     - 1.80
     - 1.60
     - 2e-7, 3e-5
   * - HEA5, kACE
     - 0.2969
     - 0.2832
     - −4.6 %
     - 12.3
     - 15.4
     - 6e-9, 3e-5

What these tests show:

-  The force error is lower on the seven cases, by 4 to 15 %. The energy error follows on four
   of them and does not change on the W database; it is higher on W-H-C with BSO4 (against
   ``lambda_krr = 1.d-3``, whose forces are 22 % worse) and on HEA5 with kACE.
-  The gain comes from fitting the two blocks together: ``kernel_fit = 'sequential'`` with the
   same scan only reaches the former fit (−3 to +5 % on the forces).
-  The selected penalties differ by seven orders of magnitude between the databases, although
   they are relative: no fixed value replaces the scan. :math:`\eta_L = \eta_K = 10^{-3}`
   without a scan gives 1.2 to 2.6 times the force error of the scan, and 7 times on the W
   database.
-  ``kernel_ridge_select``: the forces never failed. ``'loss'`` gave a force error 7 % higher on
   the W database, where a class weighted :math:`2 \times 10^{8}` decides it; ``'balanced'`` gave
   one 18 % higher on HEA5 with kACE, where it trades the forces for the energy.
-  Cost: the scan of the 17 × 17 points takes 8 to 38 s on 16 to 64 MPI ranks (927 to 2103 kernel
   columns), after 1 to 15 s for :math:`\mathbf{R}`.

Limits:

-  The held-out configurations are training configurations. The scan chooses the penalties; it
   cannot see that a test set lies farther from the training set than they do.
-  If the selected point is on the border of the grid (W database above: :math:`\eta_K` is the
   lowest of the grid), lower ``lambda_kernel_min`` or ``lambda_linear_min``: the points that
   become too ill-conditioned are left out by ``kernel_ridge_kappa_max``.
-  On a plateau of the criterion two runs can select two neighbouring points: the errors are the
   same to six digits, the weights of the ``.pot`` differ in their fourth digit.
-  ``'one_stage_joint'`` gives the errors of ``'two_stage_joint'`` when its list of ratios holds
   the ratio of the best point; a scan of the two penalties needs only ``'two_stage_joint'``.

The measurements are detailed in ``docs/README_kernels.md`` of MiLaDy (§10).


Selections of kernel sparse points
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 

In ``Milady`` the selection of sparse points (the second phase of a kernel fit; alone, a run with
``ml_type=-2`` and ``write_kernel_matrix=.true.``)
is driven by our intuition based on physics considerations 
that some parts of the database are more important than the others. 
For example if we are interested in having nice elastic constants we will make a 
special treatment for the database classes that contain elastic deformations.  
Consequently, from the complete ``database`` we select some classes that we 
will name as ``database_reference``. Beyond the algorithm of sparse points selection 
(defined by ``kernel_dump``) we bias the selection by the number of points to be selected 
from ``database`` and ``database_reference`` i.e. ``np_kernel_full`` and ``np_kernel_ref``, 
respectively.  
The selection of classes that encompass ``database_reference`` is given by the character 
variable ``classes_for_mcd`` (the name is weird because it corresponds sometimes to the most 
“smooth” classes without outliers such as molecular dynamics for perfect bulk configuration, 
elastic deformations etc). Finally the kernel is written 

The MCD/Mahalanobis selections (``kernel_dump=1`` and ``kernel_dump=2``) rank
the candidate atomic descriptors :math:`\mathbf{D}^{s,a}` by their Mahalanobis
distance to the reference set (sample mean :math:`\boldsymbol{\mu}` and
covariance :math:`\Sigma` built from the ``classes_for_mcd`` classes):

.. math::
   d_\Sigma(\mathbf{D}^{s,a}) = \left[ \left( \mathbf{D}^{s,a} - \boldsymbol{\mu} \right)^\top \Sigma^{-1} \left( \mathbf{D}^{s,a} - \boldsymbol{\mu} \right) \right]^{1/2}
   :label: kMCD

i.e. the metric of the random Fourier features with ``kernel_random_type = 2`` (here
:math:`\Sigma` is the covariance of the pool, see below). The values
:math:`d_\Sigma^{2\,p}`, :math:`p =` ``power_mcd``, are cut into :math:`M` bins of
equal width (:math:`M =` ``np_kernel_ref`` or ``np_kernel_full``). With
``kernel_dump=1`` a bin of :math:`n_b` atoms gives :math:`1 + \mathrm{nint}(r\,n_b/n)`
atoms drawn at random, :math:`r` being :math:`M` minus the number of non-empty
bins and :math:`n` the size of the pool: about :math:`M` points in all. With
``kernel_dump=2`` each non-empty bin gives its first atom, so the number of points
is the number of non-empty bins. ``kernel_dump=5`` is ``kernel_dump=1`` weighted
by a linear fit of the same descriptor: the residual per atom
:math:`|E - E_\mathrm{ZBL} - \sum_i e_i|/N` of each configuration (plus 10 % of its
root mean square) sets how many points a bin gets and which atoms are drawn in it,
so the points go where the linear model is worst.

The CUR selections (``kernel_dump=3`` and ``kernel_dump=4``) instead rank the
columns (atomic environments) of the atomic design matrix by their statistical
**leverage scores**. From the top-:math:`k` right singular vectors
:math:`\mathbf{v}_1, \ldots, \mathbf{v}_k` of that matrix (:math:`k =`
``cur_kval``), the leverage score of column :math:`j` is

.. math::
   \pi_j = \frac{1}{k} \sum_{i=1}^{k} \left( v_{ij} \right)^2
   :label: kCUR

and the columns with the largest :math:`\pi_j` are retained as sparse points
(the :math:`\pi_j` sum to one and act as column-sampling probabilities). The
``kernel_dump=4`` variant biases this sampling with the Mahalanobis metric
:math:numref:`kMCD`. The scores are computed from the :math:`D \times D` matrix
:math:`A A^\top` of the centred descriptors, never from :math:`A` itself, on at most
``kernel_cur_max_atoms`` candidate atoms per pool.

The selection is distributed over the MPI ranks: each rank keeps only the
descriptors it computed, every sum is reduced over the ranks, and every random
draw is a hash of ``seed`` and the atom, so the points do not depend on the number
of ranks or on ``procs_per_file``. The pools hold the training configurations only
(see ``kernel_points_from_test``). The points of ``database_reference`` come first in
``kernel_matrix.dat``, then the points of ``database`` not already selected; no
point is written twice. Details and validation: ``docs/README_sparse_points.md`` in
the source tree.

.. option::  write_kernel_matrix (logical)

   :math:`k_1` option. Writes or not the kernel if it is ``.true.`` or ``.false.``, respectively. 
   The kernel is written in the file ``kernel_matrix.dat``, which has the shape
   ``number_of_data_kernel+1`` :math:`\times` ``dim_desc + 4``. 
   The ASCII file ``kernel_matrix.dat`` has the following structure:

   .. code-block::

      2314 59
      1    a1 a2 ... aD   43  27  07_111_000003
      2    b1 b2 ... bD  234  12  09_111_000010
      .     .  .      .   .   .       .
      .     .  .      .   .   .       .
      .     .  .      .   .   .       .
      2314 c1 c2 ... cD  10  127  11_111_000023

   The first line gives the number of kernel sparse points (2314 in this example) and the 
   number of columns for
   each sparse point (59).
   Each following lines (again, 2314) contains in first position the id of the sparse point, 
   then followed by ``D`` real values  with the ``D`` components of the descriptor and finally 
   there are three labels that identify the origin of that sparse point: an internal id used for 
   ``Milady``, which identify the system,
   the id of atom in that system and the human readable name of the system similar to ``poscar`` 
   name file described in :ref:`Database file names<sec:dbnames>`.  In above example for 
   sparse point ``1`` is part of system  ``43`` and i correspond to atom number ``27`` 
   from the file ``07_111_000003.poscar``.
       

   Default ``.false.``

.. option:: kernel_dump (integer)

   :math:`k_1` option. Algorithm used for the selection of the
   sparse points.

   -  ``kernel_dump=1`` normalized selection of sparse points using MCD/Mahalanobis distances. There are 4 parameters to set: 
      ``power_mcd``,  ``np_kernel_ref``, ``np_kernel_full`` and reference classes given by
      ``classes_for_mcd``. More details in the paper A. Zhong et al. 2022 
      (refered as normalized MCD/Mahalanobis sparse points selection). In the tests of
      :ref:`Choosing the sparse points<sec:kernel_sparse_choice>`, CUR (``kernel_dump=3``) gave
      lower errors.

   -  ``kernel_dump=2`` draft selection of sparse points using MCD/Mahalanobis distances. There are 4 parameters to set: 
      ``power_mcd``,  ``np_kernel_ref``, ``np_kernel_full`` and reference classes given by
      ``classes_for_mcd``.   More details in the paper A. Zhong et al. 2022 
      (refered as MCD/Mahalanobis sparse points selection)

   -  ``kernel_dump=3`` selection based on CUR decomposition. *REF Mahoney* .  There are three 
      parameters that should be set: ``np_kernel_ref``, ``np_kernel_full``
      as well as the reference classes given by ``classes_for_mcd``. For advanced applications 
      there are others options for CUR descoposition, such as: ``cur_kval``, 
      ``cur_rval`` and ``cur_eps``. However, the selection of sparse points is not very sensible to these
      last 3 parameters.

   -  ``kernel_dump=4`` selection based on CUR decomposition with
      MCD/Mahalanobis sampling. It combines the CUR leverage scores of
      ``kernel_dump=3`` with the Mahalanobis biasing of ``kernel_dump=1``. It
      uses the same parameters as ``kernel_dump=3`` (``np_kernel_ref``,
      ``np_kernel_full``, ``classes_for_mcd`` and, optionally, ``cur_kval``,
      ``cur_rval`` and ``cur_eps``) together with ``power_mcd``.

   -  ``kernel_dump=5`` the bins of ``kernel_dump=1``, weighted by the residual of a
      linear fit of the same descriptor (``kernel_linear_pot``). In a kernel fit this is
      the linear fit of the first phase of the run. Alone (``ml_type=-2``), run the linear
      fit first, in the same database and with the same descriptor and ZBL settings.

   .. note::
      The CUR-based selections (``kernel_dump=3`` and ``kernel_dump=4``) no longer
      need ``scalapack_driver=.true.``. When ``c`` (``np_kernel_ref`` or
      ``np_kernel_full``) exceeds the descriptor dimension, every CUR trial
      reconstructs the descriptors exactly and the first trial is kept: CUR is then
      a sampling by leverage score.

   Default ``kernel_dump=1`` (normalized MCD/Mahalanobis selection).

.. option::  classes_for_mcd (character)

   :math:`k_1` option. It defines the classes that define the ``database_reference``. FFor examples 
   ``classes_for_mcd="10 11"`` defines the collections of all the atomic environements from the 
   classes ``10`` and ``11``. Moreover, for the case ``kernel_dump=1`` or ``kernel_dump=2`` 
   the atomic configurations,  which  belong to these classes, are used to build the 
   sample covariance matrix used to compute MCD/Mahalanobis distance.   

   Default ``classes_for_mcd= " 01 02"``

.. option::  np_kernel_ref (integer)

   :math:`k_1` option. Number of sparse points
   selected from the ``database_reference`` (defined by the atomic environements specified by 
   ``classes_for_mcd``). However, depending on the selection algorithm the selected sparse points 
   can be lower or can have a small noise around the mediam value. 

   Default ``np_kernel_ref= 200``

.. option::  np_kernel_full (integer)

   :math:`k_1` option. Number of points selected from the whole database. However,
   depending on the selection algorithm the final number of selected points can be lower or larger 
   (but not very different).

   Default ``np_kernel_full= 800``

.. option::  power_mcd (real)

   :math:`k_1` option. Defines the power of MCD / Mahalanobis statistical distance on which the 
   selection grid od sparse points is made. More details in A. Zhong et al. 2022. If you do not 
   know what to do ... leave the default value.    

   Default ``power_mcd = 0.05d0``

.. option::  cur_kval (integer)

   :math:`k_1` option. Defines the order of SVD decomposition of the atomic desing matrix in order to perform 
   the leverage column score as was introduced by **REF Mahoney**. it cannot be larger than the rank(atomic desing matrix)
   or the number of columns and rows of atomic design matrix. If it is given a  negative value then 
   the optimal value i.e. the rank(atomic desing matrix) is used.   

   Default ``cur_kval = -1``

.. option::  cur_rval (integer)

   :math:`k_1` option. Defines the number of rows selection in CUR decomposition as it was introduced by  
   **REF Mahoney**. If you are not sure about your choice, choose the default value i.e. -1.    

   Default ``cur_rval = -1``   

.. option::  cur_eps (real)

   :math:`k_1` option. Defines the error of sampling in CUR decomposition as it was introduced by  
   **REF Mahoney**. If you are nor sure about your choise, choose the default value  i.e. 1.   

   Default ``cur_eps = 1.d0``

.. option::  kernel_cur_max_atoms (integer)

   :math:`k_1` option. CUR selections (``kernel_dump=3`` and ``kernel_dump=4``): at most this
   many candidate atoms per pool. Beyond it the candidates are drawn at random, class by
   class, in proportion to the size of each class (at least one atom per class).

   Default ``kernel_cur_max_atoms = 100000``

.. option::  kernel_points_from_test (logical)

   :math:`k_1` option. If ``.true.``, the test configurations enter the pools and the statistics
   of the selection, as before 2026-12. If ``.false.``, only the training configurations do, and
   no sparse point comes from the test set.

   Default ``kernel_points_from_test = .false.``

.. option::  kernel_write_stats (logical)

   :math:`k_1` option. Writes the per-atom statistics files ``*_sigma.mcd`` and ``*_sigma.pca``.
   Set it to ``.false.`` for large databases if these files are not needed.

   Default ``kernel_write_stats = .true.``

.. option::  kernel_linear_pot (character)

   :math:`k_1` option. ``kernel_dump=5``: the potential file of the linear fit, e.g.
   ``"../lin/bso4_snap1_params.pot"``. In a kernel fit the default is the potential that the
   first phase of the run has just written.

   Default ``<descriptor>_snap1_params.pot`` in the run directory 

.. _sec:kernel_sparse_choice:

Choosing the sparse points
^^^^^^^^^^^^^^^^^^^^^^^^^^

Tests on three databases (W, W-H-C and rMD17 ethanol), with the BSO4 and kACE descriptors, 4000 to
16 000 points asked, and the PO_SCALED kernel with the same settings everywhere, not tuned
(``docs/README_sparse_points.md`` in the source tree, §6.5):

- Use CUR, ``kernel_dump=3``, by default. On W and W-H-C it gave the lowest energy error in 9 cases
  out of 12 and the lowest force error in 10, and stayed within 5 % of the best otherwise; on ethanol
  the three algorithms were within 3 %. It keeps fewer points for the same number asked, which makes
  the fit and the potential cheaper.
- The number of points matters more with large descriptors. With CUR, from 4000 to 16 000 points
  asked, the test energy error of a W kACE kernel (:math:`D = 388`) fell from 7.4 to 5.9 meV/atom,
  while a W BSO4 kernel (:math:`D = 55`) stayed at 6.2 to 6.3 meV/atom. Check the convergence on your
  test set.
- ``kernel_dump=5`` uses the linear fit of the first phase. It gave the lowest errors in two cases out of twelve
  on W and W-H-C (W BSO4 with 4000 points, the energy only; W-H-C kACE with 16 000 points).
- The selection takes seconds to tens of seconds, the fit minutes: choose the algorithm by the
  errors.
- Tune ``kernel_power`` and the penalties of the fit for each descriptor before comparing
  descriptors: ``lambda_krr`` with the former fit, or a scan of the two penalties
  (`The scan of the penalties`_), which removes that choice.

.. _sec:kernel_memory:

Parallel runs and memory
^^^^^^^^^^^^^^^^^^^^^^^^

The selection and the fit share out the configurations of the database between groups of ``procs_per_file``
MPI ranks. A group computes the descriptors of a contiguous block of configurations (in
:math:`k_2`, also their rows of the design matrix); the ranks of a group share the atoms of each
configuration. The blocks have equal costs, the cost of a configuration being its number of atoms
plus its number of fit rows (one energy, three force components per atom, six stress
components). The output gives the share of the largest group:

.. code-block:: none

   ML: configurations cut into 8 groups by cost (atoms + fit rows, train configurations): largest group  12.58 % of the cost (ideal  12.50 %; same number of configurations per group:  67.07 %)

.. option::  procs_per_file (integer)

   :math:`k_1` and :math:`k_2` option. Number of MPI ranks that compute a configuration together.
   With many small configurations, groups of 1 to 16 ranks are much faster than the default: the
   selection on a W database (2933 configurations, kACE) takes 11 s on 128 ranks with
   ``procs_per_file=1`` or ``4``, 28 s with the default; on a W-H-C database (3532
   configurations), 22 s on 512 ranks with ``procs_per_file=4``, 91 s with the default. Keep
   several ranks per group for configurations of thousands of atoms, and take the number of ranks
   as a multiple of ``procs_per_file``. The sparse points do not depend on it; a fit depends on
   it at the round-off level only.

   Default: the number of MPI ranks (one group)

.. option::  jacobian_chunk_gb (real)

   :math:`k_2` option, linear fits too. Budget per rank, in GB, of the derivatives of the
   descriptors and of the kernel features with respect to the positions,
   :math:`24\,(n_\mathrm{neigh}+1)\,(D+M)` bytes per atom (:math:`n_\mathrm{neigh}` the size of
   the neighbour arrays, :math:`D` the descriptor dimension, :math:`M` the number of sparse
   points). Beyond it the atoms of a configuration are processed by blocks. Not with the
   descriptors BEHLER and MILADY, nor when the
   descriptors are written. ``jacobian_chunk_atoms`` > 0 sets the block size instead. The ranks
   of a configuration take the decision together. Builds before 2026-12-20 let each rank decide,
   and a run could stop with ``MPI_ERR_TRUNCATE`` or hang when only some of them took blocks; with
   such a build, set ``jacobian_chunk_gb = 0``.

   Default ``jacobian_chunk_gb = 2``

**Memory per rank.** The selection keeps on each rank the descriptors of the atoms it computed,
:math:`8\,D\,N_a/P` bytes (:math:`N_a` the training atoms, :math:`P` the ranks), and a few
:math:`D \times D` matrices: about 0.5 GB per rank for :math:`2.4 \times 10^5` atoms and
:math:`D = 1236`.

A fit holds the design matrix, one row per energy, force and stress component
(:math:`N_\mathrm{obs}` rows) and one column per parameter (:math:`N_\mathrm{par}`: the linear
parameters and, for a kernel, the sparse points): :math:`W = 8\,N_\mathrm{par}\,N_\mathrm{obs}`
bytes. With ``scalapack_driver=.true.``, :math:`s` the share of the rows that the group of a rank
computes (``procs_per_file``:math:`/P`; 1 with the default, one group) and :math:`J` the
derivatives of one configuration (``jacobian_chunk_gb``), a fit goes through four stages:

.. list-table::
   :header-rows: 1
   :widths: 14 30 56

   * - stage
     - memory of a rank
     - what is held
   * - build
     - :math:`s\,W + W/P + J`
     - the rows of the group on each of its ranks, the distributed matrix, the derivatives of
       the configuration being computed
   * - gather
     - :math:`2\,s\,W + W/P`
     - the rows of the group are sent to the distributed matrix from a copy
   * - solve
     - :math:`s\,W + c\,W/P`
     - :math:`c` distributed copies: 3 for a linear model, 6 (and 0.07 GB) for the kernel fit
       ``kernel_fit = 'sequential'`` without scan, 3 for the other kernel fits
       (`Fit of the kernel weights`_)
   * - test
     - :math:`s\,W + (1 + r)\,W/P + J`
     - what the solve left (:math:`r` = 1, 3 and 1.5), and the derivatives again

The estimate printed at the start of a run is the largest of the four, plus the memory that the
run already holds. Three consequences:

-  with the default ``procs_per_file`` (one group) every rank holds all the rows: the peak is
   the gather, :math:`2\,W` per rank whatever the number of ranks. With ``procs_per_file=1`` it
   is :math:`(1 + c)\,W/P`. When another value of ``procs_per_file`` brings the estimate below
   80 % of its value, the output gives it;
-  without ``scalapack_driver`` the whole matrix is on every rank and the solve runs on rank 0,
   in :math:`3\,W` for a linear model and :math:`5\,W` for a kernel;
-  to fit more points, add ranks, or give each rank more memory (fewer ranks per node).

Example (GB of :math:`2^{30}` bytes): 7950 points, :math:`N_\mathrm{obs} = 304\,094` (W
database), 32 ranks, ``procs_per_file=4``, kernel fit ``'sequential'``: :math:`W` = 18.1 GB,
solve stage :math:`(4 + 6)\,W/32` + 0.07 = 5.7 GB, measured peak 5.9 GB per rank. On the test
runs of December 2026 (6 to 32 ranks, 0.3 to 1.1 GB of design matrix) the estimate is within
17 % of the measured peak.





