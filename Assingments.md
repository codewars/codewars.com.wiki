public class Dubstep {
  public static String SongDecoder (String song)
  {
     String replaceString ="";
     for (int i =0; i < song.length(); i++)
     {
        
        replaceString = song.replaceAll("WUB", "");
    
      }
       return replaceString;
   
}
}