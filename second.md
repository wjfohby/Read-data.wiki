import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
import java.io.IOException;

public class test {

	public static void main(String[] args) throws IOException {
		// TODO Auto-generated method stub
		demo();
	}
	
	
	public static void demo() throws IOException{
		File file=new File("F:\\20171231.txt");	//文件位置
		BufferedReader br = new BufferedReader(new FileReader(file));	//读取文件
		String line = null;
		while((line = br.readLine())!= null){		
			String[] tmp = line.split(",");		//split 根据逗号分隔数字
			for(int i=0; i<tmp.length; i++)
			{
				System.out.println("\t" + tmp[1]+","+tmp[2]);	//得到经纬度
			}
		}
		
		
		br.close();
		
	}
}
