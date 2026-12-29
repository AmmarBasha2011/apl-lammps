Last updated: 2026-12-05

# مكتبة lammps للغة APL

مكتبة lammps للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `lammps`.

## التثبيت

```
عمار مكتبة تحميل lammps
```

أو من داخل مشروعك:

```apl
استورد lammps
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `lammps`، فلازم تكون متسطبة:

```
pip install lammps
```

## الكلمات اللي بتضيفها

**266 عنصراً عربياً** (الدوال: 161، الثوابت: 105).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `لامبس_بيانات_نيغ_قائمة` | `lammps.data.NeighList` | دالة |
| `لامبس_بيانات_نيغ_قائمة_جد` | `lammps.data.NeighList.find` | دالة |
| `لامبس_بيانات_نيغ_قائمة_جلب` | `lammps.data.NeighList.get` | دالة |
| `لامبس_بيلامبس_I_بي_لامبس` | `lammps.pylammps.IPyLammps` | دالة |
| `لامبس_بيلامبس_I_بي_لامبس_فيديو` | `lammps.pylammps.IPyLammps.video` | دالة |
| `لامبس_بيلامبس_I_بي_لامبس_يماج` | `lammps.pylammps.IPyLammps.image` | دالة |
| `لامبس_بيلامبس_اتوم` | `lammps.pylammps.Atom` | دالة |
| `لامبس_بيلامبس_اتوم_2_D` | `lammps.pylammps.Atom2D` | دالة |
| `لامبس_بيلامبس_اتوم_جلب` | `lammps.pylammps.Atom.get` | دالة |
| `لامبس_بيلامبس_اتوم_قائمة` | `lammps.pylammps.AtomList` | دالة |
| `لامبس_بيلامبس_اوتبوت_كابتور` | `lammps.pylammps.OutputCapture` | دالة |
| `لامبس_بيلامبس_بي_لامبس` | `lammps.pylammps.PyLammps` | دالة |
| `لامبس_بيلامبس_بي_لامبس_أغلق` | `lammps.pylammps.PyLammps.close` | دالة |
| `لامبس_بيلامبس_بي_لامبس_ألحق_كمد_هيستوري` | `lammps.pylammps.PyLammps.append_cmd_history` | دالة |
| `لامبس_بيلامبس_بي_لامبس_اكتب_سكريبت` | `lammps.pylammps.PyLammps.write_script` | دالة |
| `لامبس_بيلامبس_بي_لامبس_امسح_كمد_هيستوري` | `lammps.pylammps.PyLammps.clear_cmd_history` | دالة |
| `لامبس_بيلامبس_بي_لامبس_شغّل` | `lammps.pylammps.PyLammps.run` | دالة |
| `لامبس_بيلامبس_بي_لامبس_فيرسيون` | `lammps.pylammps.PyLammps.version` | دالة |
| `لامبس_بيلامبس_بي_لامبس_كوماند` | `lammps.pylammps.PyLammps.command` | دالة |
| `لامبس_بيلامبس_بي_لامبس_لمب_برينت` | `lammps.pylammps.PyLammps.lmp_print` | دالة |
| `لامبس_بيلامبس_بي_لامبس_لمب_معلومات` | `lammps.pylammps.PyLammps.lmp_info` | دالة |
| `لامبس_بيلامبس_بي_لامبس_ملف` | `lammps.pylammps.PyLammps.file` | دالة |
| `لامبس_بيلامبس_بي_لامبس_يفال` | `lammps.pylammps.PyLammps.eval` | دالة |
| `لامبس_بيلامبس_فاريابل` | `lammps.pylammps.Variable` | دالة |
| `لامبس_بيلامبس_فاريابل_ضبط` | `lammps.pylammps.variable_set` | دالة |
| `لامبس_فورماتس_افج_مقطع_ملف` | `lammps.formats.AvgChunkFile` | دالة |
| `لامبس_فورماتس_سجل_ملف` | `lammps.formats.LogFile` | دالة |
| `لامبس_كور_MPI_ابورت_استثناء` | `lammps.core.MPIAbortException` | دالة |
| `لامبس_كور_استثناء_تشيك` | `lammps.core.ExceptionCheck` | دالة |
| `لامبس_كور_كوماند_غلاف` | `lammps.core.command_wrapper` | دالة |
| `لامبس_كور_لامبس` | `lammps.core.lammps` | دالة |
| `لامبس_كور_لامبس_آخر_ثيرمو` | `lammps.core.lammps.last_thermo` | دالة |
| `لامبس_كور_لامبس_أغلق` | `lammps.core.lammps.close` | دالة |
| `لامبس_كور_لامبس_إنشاء_اتومس` | `lammps.core.lammps.create_atoms` | دالة |
| `لامبس_كور_لامبس_إنشاء_موليكول` | `lammps.core.lammps.create_molecule` | دالة |
| `لامبس_كور_لامبس_ادستيب_كومبوت` | `lammps.core.lammps.addstep_compute` | دالة |
| `لامبس_كور_لامبس_ادستيب_كومبوت_كل` | `lammps.core.lammps.addstep_compute_all` | دالة |
| `لامبس_كور_لامبس_افيلابل_بلوجينس` | `lammps.core.lammps.available_plugins` | دالة |
| `لامبس_كور_لامبس_افيلابل_ستيليس` | `lammps.core.lammps.available_styles` | دالة |
| `لامبس_كور_لامبس_افيلابل_يدس` | `lammps.core.lammps.available_ids` | دالة |
| `لامبس_كور_لامبس_جاثير` | `lammps.core.lammps.gather` | دالة |
| `لامبس_كور_لامبس_جاثير_اتومس` | `lammps.core.lammps.gather_atoms` | دالة |
| `لامبس_كور_لامبس_جاثير_اتومس_سوبسيت` | `lammps.core.lammps.gather_atoms_subset` | دالة |
| `لامبس_كور_لامبس_جاثير_اتومس_كونكات` | `lammps.core.lammps.gather_atoms_concat` | دالة |
| `لامبس_كور_لامبس_جاثير_انجليس` | `lammps.core.lammps.gather_angles` | دالة |
| `لامبس_كور_لامبس_جاثير_بوندس` | `lammps.core.lammps.gather_bonds` | دالة |
| `لامبس_كور_لامبس_جاثير_ديهيدرالس` | `lammps.core.lammps.gather_dihedrals` | دالة |
| `لامبس_كور_لامبس_جاثير_سوبسيت` | `lammps.core.lammps.gather_subset` | دالة |
| `لامبس_كور_لامبس_جاثير_كونكات` | `lammps.core.lammps.gather_concat` | دالة |
| `لامبس_كور_لامبس_جاثير_يمبروبيرس` | `lammps.core.lammps.gather_impropers` | دالة |
| `لامبس_كور_لامبس_جد_زوج_نيغليست` | `lammps.core.lammps.find_pair_neighlist` | دالة |
| `لامبس_كور_لامبس_جد_فيكس_نيغليست` | `lammps.core.lammps.find_fix_neighlist` | دالة |
| `لامبس_كور_لامبس_جد_كومبوت_نيغليست` | `lammps.core.lammps.find_compute_neighlist` | دالة |
| `لامبس_كور_لامبس_جلب_ثيرمو` | `lammps.core.lammps.get_thermo` | دالة |
| `لامبس_كور_لامبس_جلب_جبو_ديفيك_معلومات` | `lammps.core.lammps.get_gpu_device_info` | دالة |
| `لامبس_كور_لامبس_جلب_مبي_كوم` | `lammps.core.lammps.get_mpi_comm` | دالة |
| `لامبس_كور_لامبس_جلب_ناتومس` | `lammps.core.lammps.get_natoms` | دالة |
| `لامبس_كور_لامبس_جلب_نيغليست` | `lammps.core.lammps.get_neighlist` | دالة |
| `لامبس_كور_لامبس_جلب_نيغليست_حجم` | `lammps.core.lammps.get_neighlist_size` | دالة |
| `لامبس_كور_لامبس_جلب_نيغليست_يليمينت_نيغبورس` | `lammps.core.lammps.get_neighlist_element_neighbors` | دالة |
| `لامبس_كور_لامبس_جلب_وس_معلومات` | `lammps.core.lammps.get_os_info` | دالة |
| `لامبس_كور_لامبس_خطأ` | `lammps.core.lammps.error` | دالة |
| `لامبس_كور_لامبس_ديكود_يماج_أعلام` | `lammps.core.lammps.decode_image_flags` | دالة |
| `لامبس_كور_لامبس_ريسيت_بوكس` | `lammps.core.lammps.reset_box` | دالة |
| `لامبس_كور_لامبس_سكاتير` | `lammps.core.lammps.scatter` | دالة |
| `لامبس_كور_لامبس_سكاتير_اتومس` | `lammps.core.lammps.scatter_atoms` | دالة |
| `لامبس_كور_لامبس_سكاتير_اتومس_سوبسيت` | `lammps.core.lammps.scatter_atoms_subset` | دالة |
| `لامبس_كور_لامبس_سكاتير_سوبسيت` | `lammps.core.lammps.scatter_subset` | دالة |
| `لامبس_كور_لامبس_ضبط_شو_خطأ` | `lammps.core.lammps.set_show_error` | دالة |
| `لامبس_كور_لامبس_ضبط_فاريابل` | `lammps.core.lammps.set_variable` | دالة |
| `لامبس_كور_لامبس_ضبط_فيكس_يكستيرنال_رد_نداء` | `lammps.core.lammps.set_fix_external_callback` | دالة |
| `لامبس_كور_لامبس_ضبط_نص_فاريابل` | `lammps.core.lammps.set_string_variable` | دالة |
| `لامبس_كور_لامبس_ضبط_ينتيرنال_فاريابل` | `lammps.core.lammps.set_internal_variable` | دالة |
| `لامبس_كور_لامبس_طبّق_اتوم` | `lammps.core.lammps.map_atom` | دالة |
| `لامبس_كور_لامبس_فلوش_بوفيرس` | `lammps.core.lammps.flush_buffers` | دالة |
| `لامبس_كور_لامبس_فورك_مهلة` | `lammps.core.lammps.force_timeout` | دالة |
| `لامبس_كور_لامبس_فيرسيون` | `lammps.core.lammps.version` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_جلب_فورك` | `lammps.core.lammps.fix_external_get_force` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_ضبط_فيريال_بيراتوم` | `lammps.core.lammps.fix_external_set_virial_peratom` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_ضبط_فيريال_جلوبال` | `lammps.core.lammps.fix_external_set_virial_global` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_ضبط_فيكتور` | `lammps.core.lammps.fix_external_set_vector` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_ضبط_فيكتور_طول` | `lammps.core.lammps.fix_external_set_vector_length` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_ضبط_ينيرجي_بيراتوم` | `lammps.core.lammps.fix_external_set_energy_peratom` | دالة |
| `لامبس_كور_لامبس_فيكس_يكستيرنال_ضبط_ينيرجي_جلوبال` | `lammps.core.lammps.fix_external_set_energy_global` | دالة |
| `لامبس_كور_لامبس_فيناليز` | `lammps.core.lammps.finalize` | دالة |
| `لامبس_كور_لامبس_كليرستيب_كومبوت` | `lammps.core.lammps.clearstep_compute` | دالة |
| `لامبس_كور_لامبس_كوماند` | `lammps.core.lammps.command` | دالة |
| `لامبس_كور_لامبس_كوماندس_قائمة` | `lammps.core.lammps.commands_list` | دالة |
| `لامبس_كور_لامبس_كوماندس_نص` | `lammps.core.lammps.commands_string` | دالة |
| `لامبس_كور_لامبس_ملف` | `lammps.core.lammps.file` | دالة |
| `لامبس_كور_لامبس_يفال` | `lammps.core.lammps.eval` | دالة |
| `لامبس_كور_لامبس_يكسباند` | `lammps.core.lammps.expand` | دالة |
| `لامبس_كور_لامبس_يكستراكت_اتوم` | `lammps.core.lammps.extract_atom` | دالة |
| `لامبس_كور_لامبس_يكستراكت_اتوم_حجم` | `lammps.core.lammps.extract_atom_size` | دالة |
| `لامبس_كور_لامبس_يكستراكت_اتوم_داتاتيب` | `lammps.core.lammps.extract_atom_datatype` | دالة |
| `لامبس_كور_لامبس_يكستراكت_بوكس` | `lammps.core.lammps.extract_box` | دالة |
| `لامبس_كور_لامبس_يكستراكت_جلوبال` | `lammps.core.lammps.extract_global` | دالة |
| `لامبس_كور_لامبس_يكستراكت_جلوبال_داتاتيب` | `lammps.core.lammps.extract_global_datatype` | دالة |
| `لامبس_كور_لامبس_يكستراكت_زوج` | `lammps.core.lammps.extract_pair` | دالة |
| `لامبس_كور_لامبس_يكستراكت_زوج_ديمينسيون` | `lammps.core.lammps.extract_pair_dimension` | دالة |
| `لامبس_كور_لامبس_يكستراكت_سيتينج` | `lammps.core.lammps.extract_setting` | دالة |
| `لامبس_كور_لامبس_يكستراكت_فاريابل` | `lammps.core.lammps.extract_variable` | دالة |
| `لامبس_كور_لامبس_يكستراكت_فيكس` | `lammps.core.lammps.extract_fix` | دالة |
| `لامبس_كور_لامبس_يكستراكت_كومبوت` | `lammps.core.lammps.extract_compute` | دالة |
| `لامبس_كور_لامبس_يملك_باكاج` | `lammps.core.lammps.has_package` | دالة |
| `لامبس_كور_لامبس_يملك_ستيل` | `lammps.core.lammps.has_style` | دالة |
| `لامبس_كور_لامبس_يملك_يد` | `lammps.core.lammps.has_id` | دالة |
| `لامبس_كور_لامبس_ينكود_يماج_أعلام` | `lammps.core.lammps.encode_image_flags` | دالة |
| `لامبس_كونستانتس_جلب_كتيبيس_صحيح` | `lammps.constants.get_ctypes_int` | دالة |
| `لامبس_ملياب_بيتورتش_تورتش_غلاف` | `lammps.mliap.pytorch.TorchWrapper` | دالة |
| `لامبس_ملياب_بيتورتش_تورتش_غلاف_فوروارد` | `lammps.mliap.pytorch.TorchWrapper.forward` | دالة |
| `لامبس_ملياب_بيتورتش_كالك_ن_بارامس` | `lammps.mliap.pytorch.calc_n_params` | دالة |
| `لامبس_ملياب_بيتورتش_ونباك_يليمس` | `lammps.mliap.pytorch.UnpackElems` | دالة |
| `لامبس_ملياب_بيتورتش_ونباك_يليمس_فوروارد` | `lammps.mliap.pytorch.UnpackElems.forward` | دالة |
| `لامبس_ملياب_بيتورتش_يجنور_يليمس` | `lammps.mliap.pytorch.IgnoreElems` | دالة |
| `لامبس_ملياب_بيتورتش_يجنور_يليمس_فوروارد` | `lammps.mliap.pytorch.IgnoreElems.forward` | دالة |
| `لامبس_ملياب_بيتورتش_يليمويس_موديلس` | `lammps.mliap.pytorch.ElemwiseModels` | دالة |
| `لامبس_ملياب_بيتورتش_يليمويس_موديلس_فوروارد` | `lammps.mliap.pytorch.ElemwiseModels.forward` | دالة |
| `لامبس_ملياب_لودير_حمّل_موديل` | `lammps.mliap.loader.load_model` | دالة |
| `لامبس_ملياب_لودير_حمّل_موديل_كوكوس` | `lammps.mliap.loader.load_model_kokkos` | دالة |
| `لامبس_ملياب_لودير_حمّل_ونيفيد` | `lammps.mliap.loader.load_unified` | دالة |
| `لامبس_ملياب_لودير_حمّل_ونيفيد_كوكوس` | `lammps.mliap.loader.load_unified_kokkos` | دالة |
| `لامبس_ملياب_لودير_ديناميك_لودير` | `lammps.mliap.loader.DynamicLoader` | دالة |
| `لامبس_ملياب_لودير_ديناميك_لودير_إنشاء_مودول` | `lammps.mliap.loader.DynamicLoader.create_module` | دالة |
| `لامبس_ملياب_لودير_ديناميك_لودير_يكسيك_مودول` | `lammps.mliap.loader.DynamicLoader.exec_module` | دالة |
| `لامبس_ملياب_لودير_فعّل_مليابي` | `lammps.mliap.loader.activate_mliappy` | دالة |
| `لامبس_ملياب_لودير_فعّل_مليابي_كوكوس` | `lammps.mliap.loader.activate_mliappy_kokkos` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_ابك_MLIAP_ونيفيد` | `lammps.mliap.mliap_unified_abc.MLIAPUnified` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_ابك_MLIAP_ونيفيد_بيكل` | `lammps.mliap.mliap_unified_abc.MLIAPUnified.pickle` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_ابك_MLIAP_ونيفيد_كومبوت_جرادينتس` | `lammps.mliap.mliap_unified_abc.MLIAPUnified.compute_gradients` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_ابك_MLIAP_ونيفيد_كومبوت_ديسكريبتورس` | `lammps.mliap.mliap_unified_abc.MLIAPUnified.compute_descriptors` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_ابك_MLIAP_ونيفيد_كومبوت_فورسيس` | `lammps.mliap.mliap_unified_abc.MLIAPUnified.compute_forces` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_لج_MLIAP_ونيفيد_LJ` | `lammps.mliap.mliap_unified_lj.MLIAPUnifiedLJ` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_لج_MLIAP_ونيفيد_LJ_كومبوت_جرادينتس` | `lammps.mliap.mliap_unified_lj.MLIAPUnifiedLJ.compute_gradients` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_لج_MLIAP_ونيفيد_LJ_كومبوت_ديسكريبتورس` | `lammps.mliap.mliap_unified_lj.MLIAPUnifiedLJ.compute_descriptors` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_لج_MLIAP_ونيفيد_LJ_كومبوت_زوج_يف` | `lammps.mliap.mliap_unified_lj.MLIAPUnifiedLJ.compute_pair_ef` | دالة |
| `لامبس_ملياب_ملياب_ونيفيد_لج_MLIAP_ونيفيد_LJ_كومبوت_فورسيس` | `lammps.mliap.mliap_unified_lj.MLIAPUnifiedLJ.compute_forces` | دالة |
| `لامبس_نومبي_غلاف_نوم_بي_نيغ_قائمة` | `lammps.numpy_wrapper.NumPyNeighList` | دالة |
| `لامبس_نومبي_غلاف_نوم_بي_نيغ_قائمة_جد` | `lammps.numpy_wrapper.NumPyNeighList.find` | دالة |
| `لامبس_نومبي_غلاف_نوم_بي_نيغ_قائمة_جلب` | `lammps.numpy_wrapper.NumPyNeighList.get` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف` | `lammps.numpy_wrapper.numpy_wrapper` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_جاثير_انجليس` | `lammps.numpy_wrapper.numpy_wrapper.gather_angles` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_جاثير_بوندس` | `lammps.numpy_wrapper.numpy_wrapper.gather_bonds` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_جاثير_ديهيدرالس` | `lammps.numpy_wrapper.numpy_wrapper.gather_dihedrals` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_جاثير_يمبروبيرس` | `lammps.numpy_wrapper.numpy_wrapper.gather_impropers` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_جلب_نيغليست` | `lammps.numpy_wrapper.numpy_wrapper.get_neighlist` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_جلب_نيغليست_يليمينت_نيغبورس` | `lammps.numpy_wrapper.numpy_wrapper.get_neighlist_element_neighbors` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_داري` | `lammps.numpy_wrapper.numpy_wrapper.darray` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_فيكس_يكستيرنال_جلب_فورك` | `lammps.numpy_wrapper.numpy_wrapper.fix_external_get_force` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_فيكس_يكستيرنال_ضبط_فيريال_بيراتوم` | `lammps.numpy_wrapper.numpy_wrapper.fix_external_set_virial_peratom` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_فيكس_يكستيرنال_ضبط_ينيرجي_بيراتوم` | `lammps.numpy_wrapper.numpy_wrapper.fix_external_set_energy_peratom` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_ياري` | `lammps.numpy_wrapper.numpy_wrapper.iarray` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_يكستراكت_اتوم` | `lammps.numpy_wrapper.numpy_wrapper.extract_atom` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_يكستراكت_فاريابل` | `lammps.numpy_wrapper.numpy_wrapper.extract_variable` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_يكستراكت_فيكس` | `lammps.numpy_wrapper.numpy_wrapper.extract_fix` | دالة |
| `لامبس_نومبي_غلاف_نومبي_غلاف_يكستراكت_كومبوت` | `lammps.numpy_wrapper.numpy_wrapper.extract_compute` | دالة |
| `لامبس_يبيثون_حمّل_يبيثون_يكستينسيون` | `lammps.ipython.load_ipython_extension` | دالة |
| `لامبس_يبيثون_ماجيكس_اوتبوت_كابتور` | `lammps.ipython.magics.OutputCapture` | دالة |
| `لامبس_يبيثون_ماجيكس_لامبس_ماجيكس` | `lammps.ipython.magics.LammpsMagics` | دالة |
| `لامبس_يبيثون_ماجيكس_لامبس_ماجيكس_كابتور_لامبس_اوتبوت` | `lammps.ipython.magics.LammpsMagics.capture_lammps_output` | دالة |
| `لامبس_يكسيكوتابل_لمب` | `lammps.executable.lmp` | دالة |
| `لامبس_LMP_ERROR_ALL` | `lammps.LMP_ERROR_ALL` | ثابت |
| `لامبس_LMP_ERROR_ONE` | `lammps.LMP_ERROR_ONE` | ثابت |
| `لامبس_LMP_ERROR_WORLD` | `lammps.LMP_ERROR_WORLD` | ثابت |
| `لامبس_LMP_ERROR_وارنينج` | `lammps.LMP_ERROR_WARNING` | ثابت |
| `لامبس_LMP_ERROR_ونيفيرس` | `lammps.LMP_ERROR_UNIVERSE` | ثابت |
| `لامبس_LMP_MAX_GROUP` | `lammps.LMP_MAX_GROUP` | ثابت |
| `لامبس_LMP_SIZE_COLS` | `lammps.LMP_SIZE_COLS` | ثابت |
| `لامبس_LMP_SIZE_ROWS` | `lammps.LMP_SIZE_ROWS` | ثابت |
| `لامبس_LMP_SIZE_فيكتور` | `lammps.LMP_SIZE_VECTOR` | ثابت |
| `لامبس_LMP_STYLE_ATOM` | `lammps.LMP_STYLE_ATOM` | ثابت |
| `لامبس_LMP_STYLE_LOCAL` | `lammps.LMP_STYLE_LOCAL` | ثابت |
| `لامبس_LMP_STYLE_جلوبال` | `lammps.LMP_STYLE_GLOBAL` | ثابت |
| `لامبس_LMP_TYPE_ARRAY` | `lammps.LMP_TYPE_ARRAY` | ثابت |
| `لامبس_LMP_TYPE_سكالار` | `lammps.LMP_TYPE_SCALAR` | ثابت |
| `لامبس_LMP_TYPE_فيكتور` | `lammps.LMP_TYPE_VECTOR` | ثابت |
| `لامبس_LMP_VAR_ATOM` | `lammps.LMP_VAR_ATOM` | ثابت |
| `لامبس_LMP_VAR_EQUAL` | `lammps.LMP_VAR_EQUAL` | ثابت |
| `لامبس_LMP_VAR_فيكتور` | `lammps.LMP_VAR_VECTOR` | ثابت |
| `لامبس_LMP_VAR_نص` | `lammps.LMP_VAR_STRING` | ثابت |
| `لامبس_LMP_بوفسيز` | `lammps.LMP_BUFSIZE` | ثابت |
| `لامبس_RTLD_جلوبال` | `lammps.RTLD_GLOBAL` | ثابت |
| `لامبس_بيلامبس_LMP_VAR_ATOM` | `lammps.pylammps.LMP_VAR_ATOM` | ثابت |
| `لامبس_بيلامبس_LMP_VAR_EQUAL` | `lammps.pylammps.LMP_VAR_EQUAL` | ثابت |
| `لامبس_بيلامبس_LMP_VAR_فيكتور` | `lammps.pylammps.LMP_VAR_VECTOR` | ثابت |
| `لامبس_بيلامبس_LMP_VAR_نص` | `lammps.pylammps.LMP_VAR_STRING` | ثابت |
| `لامبس_فورماتس_سجل_ملف_STYLE_MULTI` | `lammps.formats.LogFile.STYLE_MULTI` | ثابت |
| `لامبس_فورماتس_سجل_ملف_STYLE_YAML` | `lammps.formats.LogFile.STYLE_YAML` | ثابت |
| `لامبس_فورماتس_سجل_ملف_STYLE_افتراضي` | `lammps.formats.LogFile.STYLE_DEFAULT` | ثابت |
| `لامبس_كور_LMP_MAX_GROUP` | `lammps.core.LMP_MAX_GROUP` | ثابت |
| `لامبس_كور_LMP_SIZE_COLS` | `lammps.core.LMP_SIZE_COLS` | ثابت |
| `لامبس_كور_LMP_SIZE_ROWS` | `lammps.core.LMP_SIZE_ROWS` | ثابت |
| `لامبس_كور_LMP_SIZE_فيكتور` | `lammps.core.LMP_SIZE_VECTOR` | ثابت |
| `لامبس_كور_LMP_STYLE_ATOM` | `lammps.core.LMP_STYLE_ATOM` | ثابت |
| `لامبس_كور_LMP_STYLE_LOCAL` | `lammps.core.LMP_STYLE_LOCAL` | ثابت |
| `لامبس_كور_LMP_STYLE_جلوبال` | `lammps.core.LMP_STYLE_GLOBAL` | ثابت |
| `لامبس_كور_LMP_TYPE_ARRAY` | `lammps.core.LMP_TYPE_ARRAY` | ثابت |
| `لامبس_كور_LMP_TYPE_سكالار` | `lammps.core.LMP_TYPE_SCALAR` | ثابت |
| `لامبس_كور_LMP_TYPE_فيكتور` | `lammps.core.LMP_TYPE_VECTOR` | ثابت |
| `لامبس_كور_LMP_VAR_ATOM` | `lammps.core.LMP_VAR_ATOM` | ثابت |
| `لامبس_كور_LMP_VAR_EQUAL` | `lammps.core.LMP_VAR_EQUAL` | ثابت |
| `لامبس_كور_LMP_VAR_فيكتور` | `lammps.core.LMP_VAR_VECTOR` | ثابت |
| `لامبس_كور_LMP_VAR_نص` | `lammps.core.LMP_VAR_STRING` | ثابت |
| `لامبس_كور_LMP_بوفسيز` | `lammps.core.LMP_BUFSIZE` | ثابت |
| `لامبس_كور_RTLD_جلوبال` | `lammps.core.RTLD_GLOBAL` | ثابت |
| `لامبس_كور_لامبس_INT` | `lammps.core.LAMMPS_INT` | ثابت |
| `لامبس_كور_لامبس_INT64` | `lammps.core.LAMMPS_INT64` | ثابت |
| `لامبس_كور_لامبس_INT64_2D` | `lammps.core.LAMMPS_INT64_2D` | ثابت |
| `لامبس_كور_لامبس_INT_2D` | `lammps.core.LAMMPS_INT_2D` | ثابت |
| `لامبس_كور_لامبس_داوبل` | `lammps.core.LAMMPS_DOUBLE` | ثابت |
| `لامبس_كور_لامبس_داوبل_2D` | `lammps.core.LAMMPS_DOUBLE_2D` | ثابت |
| `لامبس_كور_لامبس_نص` | `lammps.core.LAMMPS_STRING` | ثابت |
| `لامبس_كونستانتس_LMP_ERROR_ALL` | `lammps.constants.LMP_ERROR_ALL` | ثابت |
| `لامبس_كونستانتس_LMP_ERROR_ONE` | `lammps.constants.LMP_ERROR_ONE` | ثابت |
| `لامبس_كونستانتس_LMP_ERROR_WORLD` | `lammps.constants.LMP_ERROR_WORLD` | ثابت |
| `لامبس_كونستانتس_LMP_ERROR_وارنينج` | `lammps.constants.LMP_ERROR_WARNING` | ثابت |
| `لامبس_كونستانتس_LMP_ERROR_ونيفيرس` | `lammps.constants.LMP_ERROR_UNIVERSE` | ثابت |
| `لامبس_كونستانتس_LMP_MAX_GROUP` | `lammps.constants.LMP_MAX_GROUP` | ثابت |
| `لامبس_كونستانتس_LMP_SIZE_COLS` | `lammps.constants.LMP_SIZE_COLS` | ثابت |
| `لامبس_كونستانتس_LMP_SIZE_ROWS` | `lammps.constants.LMP_SIZE_ROWS` | ثابت |
| `لامبس_كونستانتس_LMP_SIZE_فيكتور` | `lammps.constants.LMP_SIZE_VECTOR` | ثابت |
| `لامبس_كونستانتس_LMP_STYLE_ATOM` | `lammps.constants.LMP_STYLE_ATOM` | ثابت |
| `لامبس_كونستانتس_LMP_STYLE_LOCAL` | `lammps.constants.LMP_STYLE_LOCAL` | ثابت |
| `لامبس_كونستانتس_LMP_STYLE_جلوبال` | `lammps.constants.LMP_STYLE_GLOBAL` | ثابت |
| `لامبس_كونستانتس_LMP_TYPE_ARRAY` | `lammps.constants.LMP_TYPE_ARRAY` | ثابت |
| `لامبس_كونستانتس_LMP_TYPE_سكالار` | `lammps.constants.LMP_TYPE_SCALAR` | ثابت |
| `لامبس_كونستانتس_LMP_TYPE_فيكتور` | `lammps.constants.LMP_TYPE_VECTOR` | ثابت |
| `لامبس_كونستانتس_LMP_VAR_ATOM` | `lammps.constants.LMP_VAR_ATOM` | ثابت |
| `لامبس_كونستانتس_LMP_VAR_EQUAL` | `lammps.constants.LMP_VAR_EQUAL` | ثابت |
| `لامبس_كونستانتس_LMP_VAR_فيكتور` | `lammps.constants.LMP_VAR_VECTOR` | ثابت |
| `لامبس_كونستانتس_LMP_VAR_نص` | `lammps.constants.LMP_VAR_STRING` | ثابت |
| `لامبس_كونستانتس_LMP_بوفسيز` | `lammps.constants.LMP_BUFSIZE` | ثابت |
| `لامبس_كونستانتس_لامبس_INT` | `lammps.constants.LAMMPS_INT` | ثابت |
| `لامبس_كونستانتس_لامبس_INT64` | `lammps.constants.LAMMPS_INT64` | ثابت |
| `لامبس_كونستانتس_لامبس_INT64_2D` | `lammps.constants.LAMMPS_INT64_2D` | ثابت |
| `لامبس_كونستانتس_لامبس_INT_2D` | `lammps.constants.LAMMPS_INT_2D` | ثابت |
| `لامبس_كونستانتس_لامبس_NONE` | `lammps.constants.LAMMPS_NONE` | ثابت |
| `لامبس_كونستانتس_لامبس_داوبل` | `lammps.constants.LAMMPS_DOUBLE` | ثابت |
| `لامبس_كونستانتس_لامبس_داوبل_2D` | `lammps.constants.LAMMPS_DOUBLE_2D` | ثابت |
| `لامبس_كونستانتس_لامبس_نص` | `lammps.constants.LAMMPS_STRING` | ثابت |
| `لامبس_لامبس_INT` | `lammps.LAMMPS_INT` | ثابت |
| `لامبس_لامبس_INT64` | `lammps.LAMMPS_INT64` | ثابت |
| `لامبس_لامبس_INT64_2D` | `lammps.LAMMPS_INT64_2D` | ثابت |
| `لامبس_لامبس_INT_2D` | `lammps.LAMMPS_INT_2D` | ثابت |
| `لامبس_لامبس_NONE` | `lammps.LAMMPS_NONE` | ثابت |
| `لامبس_لامبس_داوبل` | `lammps.LAMMPS_DOUBLE` | ثابت |
| `لامبس_لامبس_داوبل_2D` | `lammps.LAMMPS_DOUBLE_2D` | ثابت |
| `لامبس_لامبس_نص` | `lammps.LAMMPS_STRING` | ثابت |
| `لامبس_ملياب_SHLIB_سوفيكس` | `lammps.mliap.SHLIB_SUFFIX` | ثابت |
| `لامبس_نومبي_غلاف_LMP_SIZE_COLS` | `lammps.numpy_wrapper.LMP_SIZE_COLS` | ثابت |
| `لامبس_نومبي_غلاف_LMP_SIZE_ROWS` | `lammps.numpy_wrapper.LMP_SIZE_ROWS` | ثابت |
| `لامبس_نومبي_غلاف_LMP_SIZE_فيكتور` | `lammps.numpy_wrapper.LMP_SIZE_VECTOR` | ثابت |
| `لامبس_نومبي_غلاف_LMP_STYLE_ATOM` | `lammps.numpy_wrapper.LMP_STYLE_ATOM` | ثابت |
| `لامبس_نومبي_غلاف_LMP_STYLE_LOCAL` | `lammps.numpy_wrapper.LMP_STYLE_LOCAL` | ثابت |
| `لامبس_نومبي_غلاف_LMP_STYLE_جلوبال` | `lammps.numpy_wrapper.LMP_STYLE_GLOBAL` | ثابت |
| `لامبس_نومبي_غلاف_LMP_TYPE_ARRAY` | `lammps.numpy_wrapper.LMP_TYPE_ARRAY` | ثابت |
| `لامبس_نومبي_غلاف_LMP_TYPE_فيكتور` | `lammps.numpy_wrapper.LMP_TYPE_VECTOR` | ثابت |
| `لامبس_نومبي_غلاف_LMP_VAR_ATOM` | `lammps.numpy_wrapper.LMP_VAR_ATOM` | ثابت |
| `لامبس_نومبي_غلاف_LMP_VAR_EQUAL` | `lammps.numpy_wrapper.LMP_VAR_EQUAL` | ثابت |
| `لامبس_نومبي_غلاف_لامبس_INT` | `lammps.numpy_wrapper.LAMMPS_INT` | ثابت |
| `لامبس_نومبي_غلاف_لامبس_INT64` | `lammps.numpy_wrapper.LAMMPS_INT64` | ثابت |
| `لامبس_نومبي_غلاف_لامبس_INT64_2D` | `lammps.numpy_wrapper.LAMMPS_INT64_2D` | ثابت |
| `لامبس_نومبي_غلاف_لامبس_INT_2D` | `lammps.numpy_wrapper.LAMMPS_INT_2D` | ثابت |
| `لامبس_نومبي_غلاف_لامبس_داوبل` | `lammps.numpy_wrapper.LAMMPS_DOUBLE` | ثابت |
| `لامبس_نومبي_غلاف_لامبس_داوبل_2D` | `lammps.numpy_wrapper.LAMMPS_DOUBLE_2D` | ثابت |
| `لامبس_يكسيكوتابل_ROOT_DIR` | `lammps.executable.ROOT_DIR` | ثابت |
