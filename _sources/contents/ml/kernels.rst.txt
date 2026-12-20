
.. _`sec:kernel`:

Kernels
=================



Kernel regression is activated when ``MILADY`` is executed in the mode ``ml_type=1``.
The generation of a kernel potential is made in two steps as it is described
in :ref:`Examples<ex:kernel-poly>` : (i) firstly, using ``ml_type=-2`` mode with an
appropriate algorithm we choose the sparse points that define the kernel and (ii)
the parametrization of the kernel using the mode ``ml_type=1``. Here we will note the options for the
first step as :math:`k_1`, whilst for the second :math:`k_2`.

Kernels definitions
^^^^^^^^^^^^^^^^^^^

.. option::  kernel_type (integer),

   :math:`k_2` option.

   -  ``kernel_type = 1`` Square-exponential kernel

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  =  \sigma_{SE}^2 \exp{-\frac{|\mathbf{D}^{s,a} - \mathbf{x}^m |^2}{2l_{SE}^2}}
         :label: kSE       

      the values to define are :math:`\sigma_{SE}` and :math:`l_{SE}`.

   -  ``kernel_type = 4`` Polynomial kernel shifted

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  =  \left(\sigma_{SE}^2 + \frac{\mathbf{D}^{s,a} \cdot  \mathbf{x}^m }{2l_{SE}^2}  \right)^p
         :label: kPO

      the values to define are :math:`\sigma_{SE}`, :math:`l_{SE}` and
      :math:`p`.

   -  ``kernel_type = 5`` Polynomial kernel scaled 

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  =  \sigma_{SE}^2 \left( \frac{\mathbf{D}^{s,a} \cdot \mathbf{x}^m }{|\mathbf{D}^{s,a}| |\mathbf{x}^m|}  \right)^p
         :label: kPOs

      the value to define  :math:`\sigma_{SE}` and
      :math:`p`.

   -  ``kernel_type = 6`` Mahalanobis - Batchattarya kernel

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{D}^m)  =  \left[ \left( \mathbf{D}^{s,a} - \mathbf{x}^m \right)^\top  \Sigma^{-1} \left(  \mathbf{D}^{s,a} - \mathbf{x}^m \right) \right]^p
         :label: kMAHA

      :math:`p` should be defined. For the case :math:`p=1/2` there is
      Mahalanobis distance.

   -  ``kernel_type = 7`` Square-exponential (Gaussian) kernel approximated by
      **random Fourier features**. The descriptor is mapped on :math:`F` random
      projections

      .. math::
         \varphi_i(\mathbf{D}) = \sqrt{\frac{2}{F}} \cos\left( \boldsymbol{\omega}_i \cdot \mathbf{D} + b_i \right) , \quad i = 1, \ldots, F
         :label: kRFF

      with frequencies :math:`\boldsymbol{\omega}_i` drawn from a distribution
      :math:`p(\boldsymbol{\omega})` (set by ``krff_type``), phases :math:`b_i`
      uniform on :math:`[0, 2\pi]` and :math:`F =` ``np_omega``. The kernel is
      the inner product of the two feature maps

      .. math::
         \tilde{k}(\mathbf{D}^{s,a}, \mathbf{x}^m)  \approx  \sum_{i=1}^{F} \varphi_i(\mathbf{D}^{s,a})\, \varphi_i(\mathbf{x}^m)
         :label: kRFFdot

      For ``kernel_type = 7`` the frequencies are Gaussian,
      :math:`\boldsymbol{\omega}_i \sim \mathcal{N}(\mathbf{0}, \sigma_{kernel}^{-2}\,\mathbf{I})`,
      so that :math:numref:`kRFFdot` recovers the square-exponential kernel
      :math:numref:`kSE` in expectation. The parameter to define is
      ``sigma_kernel`` (typical value ``sigma_kernel = 0.05``, but try several
      values to find the one adapted to your descriptor).

   -  ``kernel_type = 44`` Polynomial kernel approximated by random features
      (same random map :math:numref:`kRFF` and inner product
      :math:numref:`kRFFdot`). It approximates the scaled polynomial kernel
      :math:numref:`kPOs` of order :math:`p =` ``kernel_power`` (usually
      ``kernel_power = 4`` is a reasonable value, at least on what we tested:
      Fe, W, some HEA and aspirin).

   -  ``kernel_type = 66`` Mahalanobis kernel approximated by random features
      (map :math:numref:`kRFF`, inner product :math:numref:`kRFFdot`), where the
      frequencies follow the Mahalanobis metric,
      :math:`\boldsymbol{\omega}_i \sim \mathcal{N}(\mathbf{0}, \Sigma^{-1})`,
      :math:`\Sigma` being the sample covariance of the reference descriptors.
      It is the random-feature counterpart of the Mahalanobis kernel
      :math:numref:`kMAHA`.

   | Default ``kernel_type = 4``

.. option::  length_kernel (real)

   :math:`k_2` option. It defines
   :math:`l_{SE}` from Eqs. :math:numref:`kSE` and :math:numref:`kPO`.

   Default ``length_kernel = 0.05d0``

.. option::  sigma_kernel (real)

   :math:`k_2` option. It defines
   :math:`\sigma_{SE}` from from Eqs. :math:numref:`kSE` and :math:numref:`kPO`. 
   In ``Milady`` for polynomial kernel is optimal 0.d0. 

   Default ``sigma_kernel = 0.d0``

   .. warning::

     Pay attetion that ``sigma_kernel = 0.d0`` for square-exponential kernel has no sense !!!

.. option::  kernel_power (real)

   :math:`k_2` option. It defines :math:`p`
   from Eqs. :math:numref:`kMAHA`. The recommended values are 3, 1
   and 1/2, respectively.

   Default ``kernel_power = 2.d0``

.. option::  np_omega (integer)

   :math:`k_2` option. The number of random features :math:`F` used by the
   random-feature kernels (``kernel_type = 7``, ``44`` and ``66``), i.e. the
   number of random projections :math:`\boldsymbol{\omega}_i` in
   :math:numref:`kRFF`. A larger value gives a more accurate approximation of
   the target kernel at a higher cost.

   Default ``np_omega = 4``

.. option::  krff_type (integer)

   :math:`k_2` option. The distribution :math:`p(\boldsymbol{\omega})` from which
   the random frequencies :math:`\boldsymbol{\omega}_i` of the random-feature
   kernels are sampled:

   -  ``krff_type = 1`` Gaussian (currently the only supported choice),
   -  ``krff_type = 2`` Cauchy,
   -  ``krff_type = 3`` Laplace.

   Default ``krff_type = 1``

Selections of kernel sparse points
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 

In ``Milady`` the selection of sparse points (``ml_type=-2`` and ``write_kernel_matrix=.true.``)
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

i.e. the same metric as the Mahalanobis kernel :math:numref:`kMAHA` (here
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
      linear fit of the same descriptor (``kernel_linear_pot``). Run the linear fit
      first, in the same database and with the same descriptor and ZBL settings.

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
   ``"../lin/bso4_snap1_params.pot"``.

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
- ``kernel_dump=5`` needs a linear fit first. It gave the lowest errors in two cases out of twelve
  on W and W-H-C (W BSO4 with 4000 points, the energy only; W-H-C kACE with 16 000 points).
- The selection takes seconds to tens of seconds, the fit minutes: choose the algorithm by the
  errors.
- Tune ``sigma_kernel``, ``kernel_power`` and ``lambda_krr`` for each descriptor before comparing
  descriptors.

Parallel runs and memory
^^^^^^^^^^^^^^^^^^^^^^^^

Both steps share out the configurations of the database between groups of ``procs_per_file``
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
   descriptors BEHLER, G2_AFS, G2_POW_SO4, G2_BISPECTRUM_SO4 and MILADY, nor when the
   descriptors are written. ``jacobian_chunk_atoms`` > 0 sets the block size instead. The ranks
   of a configuration take the decision together. Builds before 2026-12-20 let each rank decide,
   and a run could stop with ``MPI_ERR_TRUNCATE`` or hang when only some of them took blocks; with
   such a build, set ``jacobian_chunk_gb = 0``.

   Default ``jacobian_chunk_gb = 2``

**Memory per rank.** The selection keeps on each rank the descriptors of the atoms it computed,
:math:`8\,D\,N_a/P` bytes (:math:`N_a` the training atoms, :math:`P` the ranks), and a few
:math:`D \times D` matrices: about 0.5 GB per rank for :math:`2.4 \times 10^5` atoms and
:math:`D = 1236`.

The kernel fit holds the design matrix, one row per energy, force and stress component
(:math:`N_\mathrm{obs}` rows) and one column per linear parameter and per sparse point. Use
``scalapack_driver=.true.``: without it the whole matrix is on every rank and the solve runs on
rank 0. With it, a rank needs about

.. math::

   8\, M\, N_\mathrm{obs}\, (p + 5) / P \quad \text{bytes},

:math:`p` being ``procs_per_file``: each rank keeps the rows of its group, and the solve holds
about five distributed copies of the kernel block. Add about 1 GB per rank with BSO4 and 1.5 GB
with kACE (GB of :math:`2^{30}` bytes, as ``ML: memory`` prints them). Example: 7950 points,
:math:`N_\mathrm{obs} = 304\,094` (W database), 32 ranks, ``procs_per_file=4``: 5.1 GB by the
formula, a peak of 5.9 GB per rank. To fit more points, add ranks, or give each rank more memory
(fewer ranks per node).





