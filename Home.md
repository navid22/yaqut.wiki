<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
	<meta http-equiv="content-type" content="text/html; charset=utf-8" />
	<meta http-equiv="Content-Language" content="IR-fa" />
	<title><-BlogAndPostTitle-></title>
	<meta name="description" content="<-BlogAndPostTitle-> - <-BlogDescription->" />
	<meta name="keywords" content="<-BlogAndPostTitle->,<-BlogId->, Blog, Weblog, Persian,Iran, Iranian, Farsi, Weblogs, Blogs" />
	<link rel="stylesheet" type="text/css" href="http://www.ashoora.biz/weblog/md/12/style.css" />
	
	<script language="javascript" src="http://www.ashoora.biz/weblog/md/12/js/script.js" type="text/javascript"></script>
	<!--[if IE 8]> 
		<link rel="stylesheet" type="text/css" href="http://www.ashoora.biz/weblog/md/12/ie8.css" />
	<![endif]-->
	<!--[if IE 7]> 
		<link rel="stylesheet" type="text/css" href="http://www.ashoora.biz/weblog/md/12/ie7.css" />
	<![endif]-->
	<!--[if IE 6]> 
		<link rel="stylesheet" type="text/css" href="http://www.ashoora.biz/weblog/md/12/ie6.css" />
	<![endif]-->
	<script  language="javascript">
  function GetBC(lngPostid)
   {
       intTimeZone=<-BlogTimeZone->;
       strBlogId="<-BlogId->";
       intCount=-1;
       strResult="";
       try {
	  for (i=0;i<BlogComments.length;i+=2)
	  {
	       if (BlogComments[i]==lngPostid)
	       intCount=BlogComments[i+1] ;
	  }
           }  catch( e) {
           }
  if ( intCount==-1)  strResult="آرشيو نظرات";
    if ( intCount==0)  strResult="نظر بدهيد";
    if ( intCount==1)  strResult="يک نظر";
    if ( intCount>1)  strResult=intCount + " نظر" ;
  
  strUrl="/comments/?blogid=" +strBlogId + "&postid=" + lngPostid + "&timezone=" + intTimeZone ;
  strResult ="<a href=\"javascript:void(0)\" onclick=\"javascript:window.open('" + strUrl + "','blogfa_comments','status=yes,scrollbars=yes,toolbar=no,menubar=no,location=no ,width=500px,height=500px')\" >" +  strResult + " </a>" ;

  document.write ( strResult ) ;
 }
 
function OpenLD()
{
  window.open('/links','blogfa_ld','status=yes,scrollbars=yes,toolbar=no,menubar=no,location=no ,width=500px,height=500px');
  return true;
}
</script>
</head>
<body>
	<div align="center" style="margin:0;">
		<div id="headerbg">
			<div id="header">
				<div id="pagetitle">
					<-BlogTitle->
				</div>
				<div id="slideshow">
					<div id="gallery">
						<a href="#" class="show" title="Slide 1"><img src="http://www.ashoora.biz/weblog/md/12/images/slide1.jpg" width="269" height="429" title="Slide 1" alt="Slide 1" rel="Slide 1"/></a>
						<a href="#" title="Slide 2"><img src="http://www.ashoora.biz/weblog/md/12/images/slide2.jpg" width="269" height="429" title="Slide 2" alt="Slide 2" rel="Slide 2"/></a>
					</div>
					<div style="clear:both;"></div>
				</div>
				<div id="slidebg"></div>
			</div>
		</div>
		<div id="pagebg">
			<div id="pagepadding">
				<div id="sidebar">
					<div id="blockr">
					<!--<block_about>-->
					<BlogProfile>
						<div class="blocktop">
							<div class="blocktitle">درباره</div>
						</div>
						<div class="blockbody">
							<div class="blockcontent">
								<center>
									<img src="<-BlogPhotoLink->" />
								</center>
								<br />
								 <div style="width:85%;text-align:justify "><-BlogAbout-></div>
							</div>
						</div>
						</BlogProfile>
					<!--</block_about>-->
						<!--<block_menu>-->
						<div class="blocktop">
							<div class="blocktitle">منوی اصلی</div>
						</div>
						<div class="blockbody">
							<div class="blockcontent">
								<ul>
									<li><a href="<-BlogUrl->">صفحه اصلي</a></li>
									<li><a href="mailto:<-BlogEmail->">پست الکترونيک</a></li>
									<li><a href="<-BlogArchiveLink->">آرشيو وبلاگ</a></li>
									<li><a href="/posts/">عناوين مطالب </a></li>
									<li><BlogProfileLinkBlock><a href="<-BlogProfileLink->">پروفايل </a></BlogProfileLinkBlock></li>
									<li><a href="<-BlogXmlLink->" title="آر اس اس">آر اس اس</a></li>
								</ul>
							</div>
						</div>
						<!--</block_menu>-->
						<!--<block_category>-->
						<BlogCategoriesBlock>
							<div class="blocktop">
								<div class="blocktitle">موضوعات وبلاگ</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<ul>
										 <BlogCategories>
											<li><a href="<-CategoryLink->"><-CategoryName-></a></li>
										</BlogCategories>
									</ul>
								</div>
							</div>
						</BlogCategoriesBlock>
						<!--</block_category>-->
						<!--<block_vasiat>-->
							<div class="blocktop">
								<div class="blocktitle">وصیتنامه شهدا</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<style type="text/css">//Ashoora.ir|Shohada Begins</style><script type="text/javascript" src="http://www.ashoora.biz/mazhabi-projects/png.js"></script><script type="text/javascript" src="http://www.ashoora.biz/mazhabi-projects/shohada/shohada.php?mod=6&cat=1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1&color3=FF0000&color2=663300&color1=000000&width=160"></script><a href="http://www.ashoora.ir/" class="ashoora_tool_link">&#1608;&#1589;&#1740;&#1578; &#1588;&#1607;&#1583;&#1575;</a><style type="text/css">//Ashoora.ir|Shohada Ends</style>
								</div>
							</div>
						<!--</block_vasiat>-->
						<!--<block_link>-->
						<BlogLinksBlock>
							<div class="blocktop">
								<div class="blocktitle">لينک دوستان</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<ul>
										<BlogLinks>
											<li><a href="<-LinkUrl->" target="_blank" ><-LinkTitle-></a></li>
										</BlogLinks>
										<li><a href="http://www.ashoora.ir/" target="_blank">پايگاه جامع عاشورا</a></li>
										<li><a href="http://www.ashoora.ir/" target="_blank">ابزار و قالب وبلاگ</a></li>
									</ul>
								</div>
							</div>
						</BlogLinksBlock>
						<!--</block_link>-->
						<!--<block_linkdaily>-->
						<BlogLinkDumpBlock>
							<div class="blocktop">
								<div class="blocktitle">پيوندهاي روزانه</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<ul>
										<BlogLinkDump>
												<li><a href="<-LinkUrl->" target="_blank" title="<-LinkDescription->" ><-LinkTitle-></a></li>
										 </BlogLinkDump>
										<br />
										<li><b><a href="javascript:void(0)" onclick ="OpenLD();">آرشيو پيوندهاي روزانه</a></b></li>
									</ul>
								</div>
							</div>
						</BlogLinkDumpBlock>
						<!--</block_linkdaily>-->
					<!--<block_author>-->
						<BlogAuthorsBlock>
							<div class="blocktop">
								<div class="blocktitle">نويسندگان</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<ul>
										 <BlogAuthors>
											<li><a href="<-AuthorLink->" ><-AuthorName-></a></li>
										 </BlogAuthors>
									</ul>
								</div>
							</div>
						</BlogAuthorsBlock>
						<!--</block_author>-->
					</div>
					<div id="blockr2">		
						<!--<block_search>-->
						<cb:block_search>
						<div class="blocktop">
							<div class="blocktitle">جستجو</div>
						</div>
						<div class="blockbody">
							<div class="blockcontent">
								<center>
									<div id="search">
										<form target=_new method=get action=http://www.google.com/search>
								<input id="searchtxt" type="text" name="search_text" />
									<input id="searchbt" type="submit" value="" />
									<input value="<-BlogUrl->" type=hidden name=sitesearch checked=''>
									<input type=hidden name=ie value=UTF-8><input type=hidden name=oe value=UTF-8></form>
									</div>
								</center>
							</div>
						</div>
						</cb:block_search>
						<!--</block_search>-->
						<!--<block_recent>-->
						<BlogPreviousItemsBlock>
							<div class="blocktop">
								<div class="blocktitle">مطالب پيشين</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<ul>
										<BlogPreviousItems items="10"  >
											<li><a href="<-PostLink->"><-PostTitle-></a></li>
										</BlogPreviousItems>
									</ul>
								</div>
							</div>
						</BlogPreviousItemsBlock>
						<!--</block_recent>-->
						<!--<block_archive>-->
							<div class="blocktop">
								<div class="blocktitle">آرشيو مطالب</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									<ul>
									
									<BlogArchive maxitems="10" archivetitle="دیگر صفحات" >

											<li><a dir="rtl" href="<-ArchiveLink->"><-ArchiveTitle-></a></li>
									</BlogArchive>
									</ul>
								</div>
							</div>
							<div class="blockdown"></div>
						<!--</block_archive>-->
						<!--<block_Logo>-->
						<div class="blocktop">
							<div class="blocktitle">لوگوی دوستان</div>
						</div>
						<div class="blockbody">
							<div class="blockcontent">
								<center>
									<a href="http://www.ashoora.ir/" title="پایگاه جامع عاشورا" target="_blank"><img src="http://www.ashoora.ir/images/logos/logo5.jpg" title="پایگاه جامع عاشورا" alt="ابزار و قالب وبلاگ" /></a>
								</center>
							</div>
						</div>
						<!--</block_Logo>-->				
						<!--<block_custom>-->
						<div class="blocktop">
							<div class="blocktitle">کاربردی</div>
						</div>
						<div class="blockbody">
							<div class="blockcontent">
								<-BlogCustomHtml->
							</div>
						</div>
						<!--</block_custom]-->
						<!--<block_tag>-->
						<BlogTagsBlock>
							<div class="blocktop">
								<div class="blocktitle">ابر برچسب ها</div>
							</div>
							<div class="blockbody">
								<div class="blockcontent">
									 <BlogTags>
										<a href="<-TagLink->" target="_blank"><-TagName-></a> <span dir="rtl">(<-TagCount->)</span>&nbsp;,&nbsp;
									 </BlogTags>
								</div>
							</div>
						</BlogTagsBlock>
						<!--</block_tag>-->
					</div>
				</div>
				<div id="content">
					
					<!--<POST>-->
					<BLOGFA>
							<div class="posttop">
								<div class="posttitle">
									<a href="<-PostLink->" title="<-PostLink->" target="_blank"><-PostTitle-></a>
									<span style="float:left;" class="comment"><BlogComment> <script type="text/javascript">GetBC(<-PostId->);</script>   </BlogComment></span>
								</div>
								<div class="postinfo"><-PostDate-> ساعت&nbsp;<-PostTime-> | توسط : <a href="<-PostAuthorLink->"><-PostAuthor-></a></div>
							</div>
							<div class="postbody">
								<div class="postcontent">
									<-PostContent->
									<br />
									<div class="postmore"><strong><BlogExtendedPost><a href="<-PostLink->">ادامه مطلب</a></BlogExtendedPost></strong></div>
									<BlogPostTagsBlock>
											<br /><br /><span style="font-size:11px;">برچسب ها : </span>
											<BlogPostTags separator=", "><span style="font-size:11px;"><a href="<-TagLink->"><-TagName-></a></span></BlogPostTags>
										</BlogPostTagsBlock>
									
									<BlogPostCategoriesBlock>
										<br /><br />
										<strong>موضوع : </strong>
										<br />
										<BlogPostCategories><a href="<-CategoryLink->" title="<-CategoryName->"><-CategoryName-></a>&nbsp;,&nbsp;</BlogPostCategories>
									</BlogPostCategoriesBlock> 
								</div>
							</div>
							<div class="postdown"></div>
						</BLOGFA>
							<br /><br />
						<BlogNextAndPreviousBlock>
<div style="width:100%">
<BlogPreviousPageBlock>
<div style="width:45%;float:right;font-weight:bold"><a href="<-BlogPreviousPageLink->">مطالب جديدتر</a></div>
</BlogPreviousPageBlock>
<BlogNextPageBlock>
<div style="width:45%;float:left;font-weight:bold;"><a href="<-BlogNextPageLink->">مطالب قديمي‌تر</a></div>
</BlogNextPageBlock>
</div>
</BlogNextAndPreviousBlock><img src="http://www.ashoora.biz/weblog/pixel_4222.gif" alt="" />
					<!--</POST]-->
				</div>	
				<div style="clear: both;"></div>
			</div>
		</div>
		<div id="footer">
			<div id="footertitle">
				<a href="http://www.ashoora.ir/" title="مرجع دریافت ابزار و قالب وبلاگ" target="_blank"><strong>مرجع دریافت ابزار و قالب وبلاگ</strong></a>
				&nbsp; | &nbsp;
				<a href="http://www.ashoora.ir/" title="طراحی توسط عاشورا" target="_blank"><strong>Designed By Ashoora.ir</strong></a>
			</div>
		</div>
	</div>
</body>
</html>