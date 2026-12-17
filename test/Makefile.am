
clean-local:
	@echo ""
	@echo "*============================================================*"
	@echo " Cleaning files in :"; pwd
	@echo "*============================================================*"
	@echo ""
	rm  -f *~ *.log
	rm  -f *.tmp *.vtk *.vtu *.med


maintainer-clean-local: clean-local
	@echo ""
	@echo "*============================================================*"
	@echo " Cleaning automake generated files"
	@echo "*============================================================*"
	@echo ""
	rm  -rf Makefile Makefile.in

EXTRA_DIST = check_2d_dual_vtu.py check_3d_planarity.py check_3d_regularization.py \
	check_3s_circumcentric.py check_3s_regularization.py open_surface.msh3d \
	non_delaunay_pair.mesh3d obtuse_delaunay_pair.mesh3d disconnected_tets.mesh \
	near_degenerate_voronoi_vertex.mesh near_degenerate_voronoi_vertex_boundary.mesh \
	mesh_requiring_perturbation.mesh mesh_requiring_local_perturbation.mesh \
	NonDelaunayVoronoi3D.edp regular_pentagon.mesh \
	regular_surface.msh3d regular_tetra.mesh3d

# These tests load build-tree plugins directly and bypass run/PDMT, which
# normally exports the MED runtime library paths. Use configure substitutions
# here so local builds and CI workspaces do not need a hard-coded path.
MED_TEST_ENV =
if HAVEDEPENDENCIES
MED_TEST_ENV += LD_LIBRARY_PATH="$(PDMT_HDF5_DIR)/lib:$(PDMT_MEDFILE_DIR)/lib:$(PDMT_MEDCOUPLING_DIR)/lib:$${LD_LIBRARY_PATH}"
endif
if HAVEMED
MED_TEST_ENV += LD_LIBRARY_PATH="$(hdf5)/lib:$(medfile)/lib:$(medcoupling)/lib:$${LD_LIBRARY_PATH}"
endif

check-local: test-vtk test-msh test-mesh test-med test-2d-modes test-3d \
	test-3d-circumcentric-cli test-conserve-edge test-3s test-med-3d
	@echo ""
	@echo "*============================================================*"
	@echo " performing check for pdmt"
	@echo "*============================================================*"
	@echo ""

.PHONY: UnitTestConvexHull UnitTestCovexHull
UnitTestCovexHull: UnitTestConvexHull

UnitTestConvexHull: UnitTestConvexHull.edp
	$(MED_TEST_ENV) $(FFMPI) -np 1 UnitTestConvexHull.edp -v 0 -ns -nw > UnitTestConvexHull.log

test-2d-modes: check_2d_dual_vtu.py
	./../run/PDMT --dimension 2 --mesh square --square_mesh_size 4 --mode smooth_dual --out_mesh test_2d_smooth.vtu > test_2d_smooth.log
	python3 ./check_2d_dual_vtu.py test_2d_smooth_0000.vtu --expect-polygons 15 --expect-boundary 24
	./../run/PDMT --dimension 2 --mesh square --square_mesh_size 4 --mode smooth_dual --smooth_iterations 3 --smooth_relaxation 0.3 --out_mesh test_2d_smooth_regularized.vtu > test_2d_smooth_regularized.log
	python3 ./check_2d_dual_vtu.py test_2d_smooth_regularized_0000.vtu --expect-polygons 15 --expect-boundary 24 --regularized-from test_2d_smooth_0000.vtu
	./../run/PDMT --dimension 2 --mesh square --square_mesh_size 4 --mode subdivided_dual --out_mesh test_2d_subdivided_square.vtu > test_2d_subdivided_square.log
	python3 ./check_2d_dual_vtu.py test_2d_subdivided_square_0000.vtu --expect-polygons 15 --expect-boundary 24 --more-connectivity-than test_2d_smooth_0000.vtu
	./../run/PDMT --dimension 2 --mesh square --square_mesh_size 4 --mode subdivided_dual --smooth_iterations 3 --smooth_relaxation 0.3 --out_mesh test_2d_subdivided_regularized.vtu > test_2d_subdivided_regularized.log
	python3 ./check_2d_dual_vtu.py test_2d_subdivided_regularized_0000.vtu --expect-polygons 15 --expect-boundary 24 --regularized-from test_2d_subdivided_square_0000.vtu
	./../run/PDMT --dimension 2 --mesh circle --circle_mesh_size 24 --mode subdivided_dual --out_mesh test_2d_subdivided_circle.vtu > test_2d_subdivided_circle.log
	python3 ./check_2d_dual_vtu.py test_2d_subdivided_circle_0000.vtu
	./../run/PDMT --dimension 2 --mesh regular_pentagon.mesh --mode circumcentric_dual --out_mesh test_2d_circumcentric.vtu > test_2d_circumcentric.log
	python3 ./check_2d_dual_vtu.py test_2d_circumcentric_0000.vtu --expect-polygons 6 --expect-boundary 10 --circumcentric-primal regular_pentagon.mesh

test-3d: UnitTest3D.edp NonDelaunayVoronoi3D.edp single_tetra.mesh3d \
	offcenter_cube.mesh3d regular_tetra.mesh3d non_delaunay_pair.mesh3d \
	obtuse_delaunay_pair.mesh3d disconnected_tets.mesh
	$(MED_TEST_ENV) $(FFMPI) -np 1 UnitTest3D.edp -v 0 -nw > UnitTest3D.log
	python3 ./check_3d_regularization.py offcenter_unsmoothed_0000.vtu offcenter_regularized_0000.vtu
	python3 ./check_3d_planarity.py regular_tetra_circumcentric_0000.vtu --check-simple --check-closed
	python3 ./check_3d_planarity.py obtuse_pair_circumcentric_0000.vtu --check-simple --check-closed --expected-volume 0.005480587530900128 --volume-tolerance 1e-6
	$(MED_TEST_ENV) $(FFMPI) -np 1 NonDelaunayVoronoi3D.edp -v 0 -nw > NonDelaunayVoronoi3D.log
	python3 ./check_3d_planarity.py non_delaunay_circumcentric_0000.vtu --check-simple --check-closed --expected-volume 0.1833333333333333 --volume-tolerance 1e-8
	python3 ./check_3d_planarity.py disconnected_tets_circumcentric_0000.vtu --check-simple --check-closed --expected-volume 0.66675

test-3d-circumcentric-cli: check_3d_planarity.py near_degenerate_voronoi_vertex.mesh \
	near_degenerate_voronoi_vertex_boundary.mesh mesh_requiring_perturbation.mesh \
	mesh_requiring_local_perturbation.mesh
	rm -f near_degenerate_voronoi_vertex_cli_0000.vtu near_degenerate_voronoi_vertex_boundary_cli_0000.vtu \
		mesh_requiring_perturbation_cli_0000.vtu mesh_requiring_perturbation_global_cli_0000.vtu \
		mesh_requiring_local_perturbation_cli_0000.vtu
	./../run/PDMT --dimension 3 --mesh near_degenerate_voronoi_vertex.mesh \
		--mode circumcentric_dual --out_mesh near_degenerate_voronoi_vertex_cli.vtu > near_degenerate_voronoi_vertex_cli.log
	python3 ./check_3d_planarity.py near_degenerate_voronoi_vertex_cli_0000.vtu \
		--check-simple --check-closed --expected-volume 61.95013302692671 --volume-tolerance 1e-6
	./../run/PDMT --dimension 3 --mesh near_degenerate_voronoi_vertex_boundary.mesh \
		--mode circumcentric_dual --out_mesh near_degenerate_voronoi_vertex_boundary_cli.vtu > near_degenerate_voronoi_vertex_boundary_cli.log
	python3 ./check_3d_planarity.py near_degenerate_voronoi_vertex_boundary_cli_0000.vtu \
		--check-simple --check-closed --expected-volume 393.4114628117377 --volume-tolerance 1e-6
	./../run/PDMT --dimension 3 --mesh mesh_requiring_perturbation.mesh \
		--mode circumcentric_dual --out_mesh mesh_requiring_perturbation_cli.vtu \
		> mesh_requiring_perturbation_cli.log 2>&1
	grep -q '^WARNING:.*input mesh perturbation' mesh_requiring_perturbation_cli.log
	python3 ./check_3d_planarity.py mesh_requiring_perturbation_cli_0000.vtu \
		--check-simple --check-closed --expected-volume 57574.70744405691 --volume-tolerance 1e-6
	./../run/PDMT --dimension 3 --mesh mesh_requiring_perturbation.mesh \
		--mode circumcentric_dual --mesh_perturbation_scope global \
		--out_mesh mesh_requiring_perturbation_global_cli.vtu \
		> mesh_requiring_perturbation_global_cli.log 2>&1
	grep -q '^WARNING:.*retrying with input mesh perturbation' mesh_requiring_perturbation_global_cli.log
	python3 ./check_3d_planarity.py mesh_requiring_perturbation_global_cli_0000.vtu \
		--check-simple --check-closed --expected-volume 57574.70744405691 --volume-tolerance 1e-6
	PDMT_CHECK_INCREMENTAL_REBUILD=1 ./../run/PDMT --dimension 3 \
		--mesh mesh_requiring_local_perturbation.mesh --mode circumcentric_dual \
		--out_mesh mesh_requiring_local_perturbation_cli.vtu \
		> mesh_requiring_local_perturbation_cli.log 2>&1
	grep -q '^WARNING:.*local input mesh perturbation' mesh_requiring_local_perturbation_cli.log
	grep -q 'incremental rebuild is identical to a full rebuild' mesh_requiring_local_perturbation_cli.log
	grep 'cells recomputed after the first attempt' mesh_requiring_local_perturbation_cli.log \
		| awk '{ if ($$4 >= $$6) exit 1 }'
	python3 ./check_3d_planarity.py mesh_requiring_local_perturbation_cli_0000.vtu \
		--check-simple --check-closed --expected-volume 786574.7074440569 --volume-tolerance 1e-6

test-conserve-edge: UnitTestConserveEdge.edp physical_edge.msh3d
	$(MED_TEST_ENV) $(FFMPI) -np 1 UnitTestConserveEdge.edp -v 0 -nw > UnitTestConserveEdge.log

test-3s: UnitTest3S.edp folded_surface_edge.msh3d closed_surface.msh3d open_surface.msh3d regular_surface.msh3d
	$(MED_TEST_ENV) $(FFMPI) -np 1 UnitTest3S.edp -v 0 -nw > UnitTest3S.log
	python3 ./check_3s_circumcentric.py regular_surface.msh3d regular_surface_circumcentric_0000.vtu
	python3 ./check_3s_regularization.py open_surface_smooth_0000.vtu open_surface_smooth_regularized_0000.vtu
	python3 ./check_3s_regularization.py open_surface_subdivided_0000.vtu open_surface_subdivided_regularized_0000.vtu
	python3 ./check_3s_regularization.py open_surface_feature_0000.vtu open_surface_feature_regularized_0000.vtu

if HAVEMEDIO
test-med-3d: UnitTestMED3D.edp single_tetra.mesh3d closed_surface.msh3d folded_surface_edge.msh3d
	$(MED_TEST_ENV) $(FFMPI) -np 1 UnitTestMED3D.edp -v 0 -nw > UnitTestMED3D.log
else
test-med-3d:
endif

test-typ:
	./../run/PDMT --debug --mesh ./../msh/pentagon.mesh  --out_mesh out.typ2

test-vtk:
	./../run/PDMT --debug --mesh ./../msh/disk5holes.vtk

test-msh:
	./../run/PDMT --debug --mesh ./../msh/disk1hole.msh

test-mesh:
	./../run/PDMT --debug --mesh ./../msh/pentagon.mesh

test-med:
if HAVEMED
	./../run/PDMT --debug --mesh ./../msh/triangle1hole.med
endif
