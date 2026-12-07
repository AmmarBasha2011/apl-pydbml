# مكتبة pydbml للغة APL

مكتبة pydbml للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pydbml`.

## التثبيت

```
عمار مكتبة تحميل pydbml
```

أو من داخل مشروعك:

```apl
استورد pydbml
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pydbml`، فلازم تكون متسطبة:

```
pip install pydbml
```

## الكلمات اللي بتضيفها

**160 عنصراً عربياً** (الدوال: 142، الثوابت: 18).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيدبمل_بارسير_بارسير_بي_DBML` | `pydbml.parser.parser.PyDBML` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارس` | `pydbml.parser.parser.PyDBML.parse` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارس_ملف` | `pydbml.parser.parser.PyDBML.parse_file` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارسير` | `pydbml.parser.parser.PyDBMLParser` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارسير_بارس` | `pydbml.parser.parser.PyDBMLParser.parse` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارسير_بارس_بلويبرينت` | `pydbml.parser.parser.PyDBMLParser.parse_blueprint` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارسير_بويلد_داتاباس` | `pydbml.parser.parser.PyDBMLParser.build_database` | دالة |
| `بيدبمل_بارسير_بارسير_بي_DBML_بارسير_لوكات_تابل` | `pydbml.parser.parser.PyDBMLParser.locate_table` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_بروجيكت_بلويبرينت` | `pydbml.parser.blueprints.ProjectBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_بروجيكت_بلويبرينت_بويلد` | `pydbml.parser.blueprints.ProjectBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_بلويبرينت` | `pydbml.parser.blueprints.Blueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_تابل_بلويبرينت` | `pydbml.parser.blueprints.TableBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_تابل_بلويبرينت_بويلد` | `pydbml.parser.blueprints.TableBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_تابل_بلويبرينت_جلب_ريفيرينك_بلويبرينتس` | `pydbml.parser.blueprints.TableBlueprint.get_reference_blueprints` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_تابل_جمّع_بلويبرينت` | `pydbml.parser.blueprints.TableGroupBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_تابل_جمّع_بلويبرينت_بويلد` | `pydbml.parser.blueprints.TableGroupBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ريفيرينك_بلويبرينت` | `pydbml.parser.blueprints.ReferenceBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ريفيرينك_بلويبرينت_بويلد` | `pydbml.parser.blueprints.ReferenceBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ستيكي_نوت_بلويبرينت` | `pydbml.parser.blueprints.StickyNoteBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ستيكي_نوت_بلويبرينت_بويلد` | `pydbml.parser.blueprints.StickyNoteBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_فهرس_بلويبرينت` | `pydbml.parser.blueprints.IndexBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_فهرس_بلويبرينت_بويلد` | `pydbml.parser.blueprints.IndexBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_كولومن_بلويبرينت` | `pydbml.parser.blueprints.ColumnBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_كولومن_بلويبرينت_بويلد` | `pydbml.parser.blueprints.ColumnBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_نوت_بلويبرينت` | `pydbml.parser.blueprints.NoteBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_نوت_بلويبرينت_بويلد` | `pydbml.parser.blueprints.NoteBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_يكسبريسيون_بلويبرينت` | `pydbml.parser.blueprints.ExpressionBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_يكسبريسيون_بلويبرينت_بويلد` | `pydbml.parser.blueprints.ExpressionBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ينوم_بلويبرينت` | `pydbml.parser.blueprints.EnumBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ينوم_بلويبرينت_بويلد` | `pydbml.parser.blueprints.EnumBlueprint.build` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ينوم_عنصر_بلويبرينت` | `pydbml.parser.blueprints.EnumItemBlueprint` | دالة |
| `بيدبمل_بارسير_بلويبرينتس_ينوم_عنصر_بلويبرينت_بويلد` | `pydbml.parser.blueprints.EnumItemBlueprint.build` | دالة |
| `بيدبمل_تولس_احذف_بوم` | `pydbml.tools.remove_bom` | دالة |
| `بيدبمل_تولس_احذف_يندينتاتيون` | `pydbml.tools.remove_indentation` | دالة |
| `بيدبمل_تولس_داوبليكوت_نص` | `pydbml.tools.doublequote_string` | دالة |
| `بيدبمل_تولس_ستريب_يمبتي_أسطر` | `pydbml.tools.strip_empty_lines` | دالة |
| `بيدبمل_تولس_كومينت` | `pydbml.tools.comment` | دالة |
| `بيدبمل_تولس_يندينت` | `pydbml.tools.indent` | دالة |
| `بيدبمل_داتاباس_داتاباس` | `pydbml.database.Database` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف` | `pydbml.database.Database.add` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف_بروجيكت` | `pydbml.database.Database.add_project` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف_تابل` | `pydbml.database.Database.add_table` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف_تابل_جمّع` | `pydbml.database.Database.add_table_group` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف_ريفيرينك` | `pydbml.database.Database.add_reference` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف_ستيكي_نوت` | `pydbml.database.Database.add_sticky_note` | دالة |
| `بيدبمل_داتاباس_داتاباس_أضف_ينوم` | `pydbml.database.Database.add_enum` | دالة |
| `بيدبمل_داتاباس_داتاباس_احذف` | `pydbml.database.Database.delete` | دالة |
| `بيدبمل_داتاباس_داتاباس_احذف_بروجيكت` | `pydbml.database.Database.delete_project` | دالة |
| `بيدبمل_داتاباس_داتاباس_احذف_تابل` | `pydbml.database.Database.delete_table` | دالة |
| `بيدبمل_داتاباس_داتاباس_احذف_تابل_جمّع` | `pydbml.database.Database.delete_table_group` | دالة |
| `بيدبمل_داتاباس_داتاباس_احذف_ريفيرينك` | `pydbml.database.Database.delete_reference` | دالة |
| `بيدبمل_داتاباس_داتاباس_احذف_ينوم` | `pydbml.database.Database.delete_enum` | دالة |
| `بيدبمل_ديفينيتيونس_بروجيكت_بارس_بروجيكت` | `pydbml.definitions.project.parse_project` | دالة |
| `بيدبمل_ديفينيتيونس_تابل_بارس_تابل` | `pydbml.definitions.table.parse_table` | دالة |
| `بيدبمل_ديفينيتيونس_تابل_بارس_تابل_سيتينجس` | `pydbml.definitions.table.parse_table_settings` | دالة |
| `بيدبمل_ديفينيتيونس_تابل_جمّع_بارس_تابل_جمّع` | `pydbml.definitions.table_group.parse_table_group` | دالة |
| `بيدبمل_ديفينيتيونس_ريفيرينك_بارس_ريف` | `pydbml.definitions.reference.parse_ref` | دالة |
| `بيدبمل_ديفينيتيونس_ريفيرينك_بارس_ريف_سيتينجس` | `pydbml.definitions.reference.parse_ref_settings` | دالة |
| `بيدبمل_ديفينيتيونس_ريفيرينك_بارس_ريف_كولس` | `pydbml.definitions.reference.parse_ref_cols` | دالة |
| `بيدبمل_ديفينيتيونس_ريفيرينك_بارس_ينلين_ريلاتيون` | `pydbml.definitions.reference.parse_inline_relation` | دالة |
| `بيدبمل_ديفينيتيونس_ستيكي_نوت_بارس_ستيكي_نوت` | `pydbml.definitions.sticky_note.parse_sticky_note` | دالة |
| `بيدبمل_ديفينيتيونس_فهرس_بارس_فهرس` | `pydbml.definitions.index.parse_index` | دالة |
| `بيدبمل_ديفينيتيونس_فهرس_بارس_فهرس_سيتينجس` | `pydbml.definitions.index.parse_index_settings` | دالة |
| `بيدبمل_ديفينيتيونس_كولومن_بارس_كولومن` | `pydbml.definitions.column.parse_column` | دالة |
| `بيدبمل_ديفينيتيونس_كولومن_بارس_كولومن_سيتينجس` | `pydbml.definitions.column.parse_column_settings` | دالة |
| `بيدبمل_ديفينيتيونس_ينوم_بارس_ينوم` | `pydbml.definitions.enum.parse_enum` | دالة |
| `بيدبمل_ديفينيتيونس_ينوم_بارس_ينوم_سيتينجس` | `pydbml.definitions.enum.parse_enum_settings` | دالة |
| `بيدبمل_ديفينيتيونس_ينوم_بارس_ينوم_عنصر` | `pydbml.definitions.enum.parse_enum_item` | دالة |
| `بيدبمل_رينديرير_أساس_أساس_رينديرير` | `pydbml.renderer.base.BaseRenderer` | دالة |
| `بيدبمل_رينديرير_أساس_أساس_رينديرير_ريندير` | `pydbml.renderer.base.BaseRenderer.render` | دالة |
| `بيدبمل_رينديرير_أساس_أساس_رينديرير_ريندير_دب` | `pydbml.renderer.base.BaseRenderer.render_db` | دالة |
| `بيدبمل_رينديرير_أساس_أساس_رينديرير_رينديرير_فور` | `pydbml.renderer.base.BaseRenderer.renderer_for` | دالة |
| `بيدبمل_رينديرير_أساس_ونسوبورتيد_رينديرير` | `pydbml.renderer.base.unsupported_renderer` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_بروجيكت_ريندير_بروجيكت` | `pydbml.renderer.dbml.default.project.render_project` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_بروجيكت_ريندير_عناصر` | `pydbml.renderer.dbml.default.project.render_items` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_تابل_جلب_فول_اسم_فور_دبمل` | `pydbml.renderer.dbml.default.table.get_full_name_for_dbml` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_تابل_جمّع_ريندير_تابل_جمّع` | `pydbml.renderer.dbml.default.table_group.render_table_group` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_تابل_ريندير_تابل` | `pydbml.renderer.dbml.default.table.render_table` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_تابل_ريندير_هيدير` | `pydbml.renderer.dbml.default.table.render_header` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_تابل_ريندير_ينديكسيس` | `pydbml.renderer.dbml.default.table.render_indexes` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ريفيرينك_ريندير_خيارات` | `pydbml.renderer.dbml.default.reference.render_options` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ريفيرينك_ريندير_ريفيرينك` | `pydbml.renderer.dbml.default.reference.render_reference` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ريفيرينك_ريندير_كول` | `pydbml.renderer.dbml.default.reference.render_col` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ريفيرينك_ريندير_نوت_ينلين_ريفيرينك` | `pydbml.renderer.dbml.default.reference.render_not_inline_reference` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ريفيرينك_ريندير_ينلين_ريفيرينك` | `pydbml.renderer.dbml.default.reference.render_inline_reference` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ريفيرينك_فاليدات_فور_دبمل` | `pydbml.renderer.dbml.default.reference.validate_for_dbml` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_رينديرير_افتراضي_DBML_رينديرير` | `pydbml.renderer.dbml.default.renderer.DefaultDBMLRenderer` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_رينديرير_افتراضي_DBML_رينديرير_ريندير_دب` | `pydbml.renderer.dbml.default.renderer.DefaultDBMLRenderer.render_db` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ستيكي_نوت_ريندير_ستيكي_نوت` | `pydbml.renderer.dbml.default.sticky_note.render_sticky_note` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_فهرس_ريندير_خيارات` | `pydbml.renderer.dbml.default.index.render_options` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_فهرس_ريندير_سوبجيكتس` | `pydbml.renderer.dbml.default.index.render_subjects` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_فهرس_ريندير_فهرس` | `pydbml.renderer.dbml.default.index.render_index` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_كولومن_افتراضي_إلى_نص` | `pydbml.renderer.dbml.default.column.default_to_str` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_كولومن_ريندير_خيارات` | `pydbml.renderer.dbml.default.column.render_options` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_كولومن_ريندير_كولومن` | `pydbml.renderer.dbml.default.column.render_column` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_نوت_ريندير_نوت` | `pydbml.renderer.dbml.default.note.render_note` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_وتيلس_بريبار_نص_فور_دبمل` | `pydbml.renderer.dbml.default.utils.prepare_text_for_dbml` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_وتيلس_كوت_نص` | `pydbml.renderer.dbml.default.utils.quote_string` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_وتيلس_كومينت_إلى_دبمل` | `pydbml.renderer.dbml.default.utils.comment_to_dbml` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_وتيلس_نوت_خيار_إلى_دبمل` | `pydbml.renderer.dbml.default.utils.note_option_to_dbml` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_يكسبريسيون_ريندير_يكسبريسيون` | `pydbml.renderer.dbml.default.expression.render_expression` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ينوم_ريندير_ينوم` | `pydbml.renderer.dbml.default.enum.render_enum` | دالة |
| `بيدبمل_رينديرير_دبمل_افتراضي_ينوم_ريندير_ينوم_عنصر` | `pydbml.renderer.dbml.default.enum.render_enum_item` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_إنشاء_بودي` | `pydbml.renderer.sql.default.table.create_body` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_إنشاء_كومبونينتس` | `pydbml.renderer.sql.default.table.create_components` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_جلب_ريفيرينسيس_فور_سقل` | `pydbml.renderer.sql.default.table.get_references_for_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_جلب_ينلين_ريفيرينسيس_فور_سقل` | `pydbml.renderer.sql.default.table.get_inline_references_for_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_ريندير_تابل` | `pydbml.renderer.sql.default.table.render_table` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_ريندير_كولومن_نوتيس` | `pydbml.renderer.sql.default.table.render_column_notes` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_جينيرات_كثير_إلى_كثير_سقل` | `pydbml.renderer.sql.default.reference.generate_many_to_many_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_جينيرات_نوت_ينلين_سقل` | `pydbml.renderer.sql.default.reference.generate_not_inline_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_جينيرات_ينلين_سقل` | `pydbml.renderer.sql.default.reference.generate_inline_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_ريندير_ريفيرينك` | `pydbml.renderer.sql.default.reference.render_reference` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_فاليدات_فور_سقل` | `pydbml.renderer.sql.default.reference.validate_for_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_كول_ناميس` | `pydbml.renderer.sql.default.reference.col_names` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_رينديرير_افتراضي_SQL_رينديرير` | `pydbml.renderer.sql.default.renderer.DefaultSQLRenderer` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_رينديرير_افتراضي_SQL_رينديرير_ريندير` | `pydbml.renderer.sql.default.renderer.DefaultSQLRenderer.render` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_رينديرير_افتراضي_SQL_رينديرير_ريندير_دب` | `pydbml.renderer.sql.default.renderer.DefaultSQLRenderer.render_db` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_فهرس_إنشاء_كومبونينتس` | `pydbml.renderer.sql.default.index.create_components` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_فهرس_ريندير_بك` | `pydbml.renderer.sql.default.index.render_pk` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_فهرس_ريندير_سوبجيكت` | `pydbml.renderer.sql.default.index.render_subject` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_فهرس_ريندير_فهرس` | `pydbml.renderer.sql.default.index.render_index` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_كولومن_افتراضي_إلى_نص` | `pydbml.renderer.sql.default.column.default_to_str` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_كولومن_ريندير_كولومن` | `pydbml.renderer.sql.default.column.render_column` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_نوت_بريبار_نص_فور_سقل` | `pydbml.renderer.sql.default.note.prepare_text_for_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_نوت_جينيرات_كومينت_عند` | `pydbml.renderer.sql.default.note.generate_comment_on` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_نوت_ريندير_نوت` | `pydbml.renderer.sql.default.note.render_note` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_وتيلس_جلب_فول_اسم_فور_سقل` | `pydbml.renderer.sql.default.utils.get_full_name_for_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_وتيلس_ريوردير_تابليس_فور_سقل` | `pydbml.renderer.sql.default.utils.reorder_tables_for_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_وتيلس_كومينت_إلى_سقل` | `pydbml.renderer.sql.default.utils.comment_to_sql` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_يكسبريسيون_ريندير_يكسبريسيون` | `pydbml.renderer.sql.default.expression.render_expression` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ينوم_ريندير_ينوم` | `pydbml.renderer.sql.default.enum.render_enum` | دالة |
| `بيدبمل_رينديرير_سقل_افتراضي_ينوم_ريندير_ينوم_عنصر` | `pydbml.renderer.sql.default.enum.render_enum_item` | دالة |
| `بيدبمل_يكسيبتيونس_DBML_خطأ` | `pydbml.exceptions.DBMLError` | دالة |
| `بيدبمل_يكسيبتيونس_اتريبوت_ميسينج_خطأ` | `pydbml.exceptions.AttributeMissingError` | دالة |
| `بيدبمل_يكسيبتيونس_تابل_نوت_فاوند_خطأ` | `pydbml.exceptions.TableNotFoundError` | دالة |
| `بيدبمل_يكسيبتيونس_داتاباس_فاليداتيون_خطأ` | `pydbml.exceptions.DatabaseValidationError` | دالة |
| `بيدبمل_يكسيبتيونس_دوبليكات_ريفيرينك_خطأ` | `pydbml.exceptions.DuplicateReferenceError` | دالة |
| `بيدبمل_يكسيبتيونس_فاليداتيون_خطأ` | `pydbml.exceptions.ValidationError` | دالة |
| `بيدبمل_يكسيبتيونس_فهرس_نوت_فاوند_خطأ` | `pydbml.exceptions.IndexNotFoundError` | دالة |
| `بيدبمل_يكسيبتيونس_كولومن_نوت_فاوند_خطأ` | `pydbml.exceptions.ColumnNotFoundError` | دالة |
| `بيدبمل_يكسيبتيونس_ونكنون_داتاباس_خطأ` | `pydbml.exceptions.UnknownDatabaseError` | دالة |
| `بيدبمل_تولس_TYPE_تشيكينج` | `pydbml.tools.TYPE_CHECKING` | ثابت |
| `بيدبمل_رينديرير_أساس_TYPE_تشيكينج` | `pydbml.renderer.base.TYPE_CHECKING` | ثابت |
| `بيدبمل_رينديرير_دبمل_افتراضي_رينديرير_TYPE_تشيكينج` | `pydbml.renderer.dbml.default.renderer.TYPE_CHECKING` | ثابت |
| `بيدبمل_رينديرير_دبمل_افتراضي_وتيلس_TYPE_تشيكينج` | `pydbml.renderer.dbml.default.utils.TYPE_CHECKING` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_MANY_TO_ONE` | `pydbml.renderer.sql.default.table.MANY_TO_ONE` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_ONE_TO_MANY` | `pydbml.renderer.sql.default.table.ONE_TO_MANY` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_تابل_ONE_TO_ONE` | `pydbml.renderer.sql.default.table.ONE_TO_ONE` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_MANY_TO_MANY` | `pydbml.renderer.sql.default.reference.MANY_TO_MANY` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_MANY_TO_ONE` | `pydbml.renderer.sql.default.reference.MANY_TO_ONE` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_ONE_TO_MANY` | `pydbml.renderer.sql.default.reference.ONE_TO_MANY` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_ريفيرينك_ONE_TO_ONE` | `pydbml.renderer.sql.default.reference.ONE_TO_ONE` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_رينديرير_TYPE_تشيكينج` | `pydbml.renderer.sql.default.renderer.TYPE_CHECKING` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_وتيلس_MANY_TO_ONE` | `pydbml.renderer.sql.default.utils.MANY_TO_ONE` | ثابت |
| `بيدبمل_رينديرير_سقل_افتراضي_وتيلس_ONE_TO_MANY` | `pydbml.renderer.sql.default.utils.ONE_TO_MANY` | ثابت |
| `بيدبمل_كونستانتس_MANY_TO_MANY` | `pydbml.constants.MANY_TO_MANY` | ثابت |
| `بيدبمل_كونستانتس_MANY_TO_ONE` | `pydbml.constants.MANY_TO_ONE` | ثابت |
| `بيدبمل_كونستانتس_ONE_TO_MANY` | `pydbml.constants.ONE_TO_MANY` | ثابت |
| `بيدبمل_كونستانتس_ONE_TO_ONE` | `pydbml.constants.ONE_TO_ONE` | ثابت |
