person(pk_person, name, gender, death_date, origin)

birth(pk_birth,birth_date, fk_geographical_place, fk_person)

formation(pk_formation, name, fk_geographical_place, fk_person)

relationship(pk_relationship, type, note, fk_person1, fk_person2) 

occupation(pk_occupation, name, type, definition, fk_pursuit, fk_organisation)

organisation(pk_organisation, name, spécialisation, type, fk_geographical_place)

project(pk_project, name, definition, e_date, fk_geographical_place, fk_occupation, fk_reward)

reward(pk_reward, name, receive_date, note, fk_person)

pursuit(pk_pursuit, begin_date, end_date, note, fk_person)

geographical_place( pk_geographical_place, name, note)
