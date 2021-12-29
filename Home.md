Welcome to the sote wiki!

    user=User.query.filter_by(login='aboba').first()
    print(user.login)
    # role=Role.users .filter(roles_users.c.follower_id == user.id)
    role=Role.query.join(roles_users, (roles_users.c.user_id == user.id)).filter_by(user_id=user.id).first()
    print(role.name)
    print(role.users)
    user.role=role.name
    print(user.role)
    role=Role.query.filter_by(name='admin').first()
    print(role.users)
    print(role.id)

    try:
        role=Role(name='user', description='read')
        db.session.add(role)
        db.session.commit()
        p='pbkdf2:sha256:260000$3zBdX7KPYYWW3t6X$31468f39f7d307d0cdadc1e8c8bdf091301a7b07fea20f9d2806ef3d7cdc99cf'
        user = User(login='aboba', password=p, email='dmitrii@lechenko.me')
        user.set_role('admin')
        db.session.add(user)
        db.session.commit()
    except Exception as e:
        print(e)