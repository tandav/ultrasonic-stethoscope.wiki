Чтобы поменять chart type - заходишь в чарт - collection - series - и там выбираешь fast line

1. [chart example](http://stackoverflow.com/questions/36720596/how-to-animate-a-chart-in-visual-studio-c)
2. [Chart creating dynamically. in .net, c# - Stack Overflow](http://stackoverflow.com/questions/10622674/chart-creating-dynamically-in-net-c-sharp)
3. [норм сдвиг делают](https://www.youtube.com/watch?v=nHyKfCn3zzM)


### x-axis shift from web
```csharp
private void timer3_Tick(object sender, EventArgs e)
{
    DataPoint dp2 = new DataPoint(x, rnd.Next(100)); // datapoint from (double, double) ????
    chart1.Series[0].Points.RemoveAt(0);
    chart1.Series[0].Points.Add(dp2);
    chart1.ResetAutoValues(); // Add this line.
    x++;
}
```



```csharp
private void timer3_Tick(object sender, EventArgs e)
{
  DataPoint dp2 = new DataPoint(x, rnd.Next(100));
  Series mySeries = chart1.Series[0];
  chart1.Series.Clear();
  mySeries.Points.RemoveAt(0);
  mySeries.Points.Add(dp2);
  chart1.Series.Add(mySeries);
  x++;
}
```