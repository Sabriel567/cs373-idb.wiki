http://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-ii-templates

How to count golds, silvers, bronzes, and total:

result = session.query(
func.sum(case([(db.Medal.rank=='Gold', 1)], else_=0)),
func.sum(case([(db.Medal.rank=='Silver', 1)], else_=0)),
func.sum(case([(db.Medal.rank=='Bronze', 1)], else_=0)),
func.count(db.Medal.id)
).select_from(db.Athlete).join(db.Medal).filter(db.Athlete.id==8695)