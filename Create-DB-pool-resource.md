1.Создать пул
2. Создать ресурс jdbc/BDDataSource

    @Resource(name = " jdbc/BDDataSource", type = javax.sql.ConnectionPoolDataSource.class)
    private DataSource dataSource;
	Connection connection = dataSource.getConnection();