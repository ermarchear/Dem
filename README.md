# DemМихаил Жаров, сегодня в 6:45
public User Login(String login, String password) {
        String sql
                = "SELECT * FROM `user` "
                + "JOIN role ON userroleid = roleid "
                + "WHERE userlogin = ? AND userpassword = ?";
        try (Connection connect = DB.connection(); PreparedStatement pst
                = connect.prepareStatement(sql)) {

            pst.setString(1, login);
            pst.setString(2, password);

            ResultSet rs = pst.executeQuery();
            if (rs.next()) {
                User user = new User();

                user.setUserId(rs.getInt("UserID"));
                user.setUserName(rs.getString("UserName"));
                user.setUserSurname(rs.getString("UserSurname"));
                user.setUserPatronimic(rs.getString("UserPatronimic"));
                user.setUserLogin(rs.getString("UserLogin"));

                Role role = new Role();
                role.setRoleID(rs.getInt("RoleID"));
                role.setRoleName(rs.getString("RoleName"));
                user.setUserRoleID(role);

                return user;
            }
            pst.close();
        } catch (SQLException err) {
            JOptionPane.showMessageDialog(null, "Ошибка входа: " + err.getMessage());
        }
        return null; // не найден пользователь
    }

Михаил Жаров, вчера в 22:10
setIconImage(new javax.swing.ImageIcon(getClass().getResource("/src/resources/Icon.png")).getImage());

Михаил Жаров, вчера в 21:39
public static void loadTable(String TableName, JTable t) throws SQLException {
        try (
                Statement st = DatabaseConnection.connection().createStatement(); ResultSet rs = st.executeQuery("SELECT * FROM " + TableName)) {
            DefaultTableModel model = new DefaultTableModel();
            for (int i = 1; i <= rs.getMetaData().getColumnCount(); i++) {
                model.addColumn(rs.getMetaData().getColumnName(i));}
                while (rs.next()) {
                    Object[] r = new Object[model.getColumnCount()];
                    for (int i = 1; i <= r.length; i++) {
                        r[i - 1] = rs.getObject(i);
                    }
                    model.addRow(r);
                }
                t.setModel(model);
            }
        }
