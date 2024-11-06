person(pk_person, name, gender, birth_date, death_date, origin)

union(pk_union, fk_person, fk_partner, fk_descendants begin_date, end_date, notes)

partner(pk_partner, fk_descendants, name, gender, notes)

descendants(pk_descendants, fk_person, fk_partner, name, gender, birth_date, notes)

occupation(pk_occupation, fk_geographical_place, name, definition, notes)

pursuit(pk_pursuit, fk_person, fk_occupation, fk_organisation, begin_date, end_date, notes)

organisation(pk_organisation, fk_geographical_place, name, definition, notes)

occupation(pk_occupation, name, definition, notes)





tag(pk_tag, fk_parent_tag, name, definition, notes)

tags(pk_tags, fk_person, fk_tag, notes)
