```
private void Transaksi_Load(object sender, EventArgs e)
        {
            MySqlConnection connection = new             
            MySqlConnection("server=localhost;Database=db_laundry;username=root;password=;");
            string selectQuery = "SELECT * FROM type";
            connection.Open();

            MySqlCommand command = new MySqlCommand(selectQuery, connection);

            MySqlDataReader reader = command.ExecuteReader();

            while (reader.Read())
            {
                comboBox1.Items.Add(reader.GetString("name"));
            }

            connection.Close();
        }
```