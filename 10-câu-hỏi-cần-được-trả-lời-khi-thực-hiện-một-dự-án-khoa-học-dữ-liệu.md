Tham khảo từ https://www.coursera.org/learn/data-science-methodology/lecture/9T8nq/course-summary

## Từ vấn đề tới cách tiếp cận
1. Vấn đề bạn đang giải quyết là gì?
2. Sử dụng dữ liệu thế nào để trả lời câu hỏi?

## Làm việc với dữ liệu
3. Bạn cần dữ liệu nào để trả lời câu hỏi?
4. Dữ liệu đến từ đâu (nhận dạng các nguồn của dữ liệu) và làm thế nào bạn có được nó?
5. Dữ liệu bạn thu thập được có biểu diễn cho vấn đề bạn đang giải quyết?
6. Những công việc nào cần làm thêm để thao tác và làm việc với dữ liệu?

## Đưa ra câu trả lời
7. Dữ liệu có thể được mô phỏng như thế nào để trả lời câu hỏi?
8. Model bạn xây dựng được có thực sự trả lời câu hỏi ban đầu hay nó cần phải được tuỳ chỉnh thêm để làm điều đó?
9. Bạn có thể triển khai model ra thực tế được không?
10. Bạn có thể lấy được những ý kiến phản hồi về model được không.

## Cách tiếp cận phân tích
Khi ta đã định nghĩa được vấn đề cần giải quyết, ta cần lưạ chọn một cách tiếp cận phân tích cho vấn đề, việc lưạ chọn cần được xem xét trong ngữ cảnh của vấn đề cần giải quyết. Việc lựa chọn cách tiếp cận nghĩa là nhận dạng các kiểu mẫu (patterns) cần tới để trả lời câu hỏi được đặt ra. Nếu câu hỏi hỏi là xác định xác xuất xảy ra của một hành động, khi đó ta sử dụng một mô hình dự đoán. Còn khi câu hỏi là về mối quan hệ giữa các biến thì ta cần một mô hình mô tả. Ta cũng có thể có một mô hình tìm các nhóm hành động tương tự nhau dựa trên các sự kiện và sở thích. Phân tích thống kê áp dụng cho các vấn đề yêu cầu đếm (counts). Ví dụ nếu câu hổi yêu cầu một đáp án là có hay không, đúng hay sai, khi đó cách tiếp cận phân loại và dự đoán một kết quả sẽ phù hợp.

## Các yêu cầu về dữ liệu
Hình dung nếu bạn muốn làm món mì Spagetti nhưng bạn không biết lấy các nguyên liệu đúng để làm nó, khi đó khả năng thành công của bạn sẽ không cao. Hãy xem phương thức khoa học dữ liệu như là nấu ăn với dữ liệu. Mỗi bước trong đó đều quan trọng trong việc làm ra một món ăn. Nếu cái bạn cần tìm là công thức, thì dữ liệu là các nguyên liệu, khi đó người phân tích dữ liệu sẽ cần nhận dạng: nguyên liệu nào cần thiết để nấu món ăn, tìm nguồn nguyên liệu này ở đâu, làm thế nào để làm việc và hiểu dữ liệu, làm thế nào để chuẩn bị dữ liệu để phục vụ cho yêu cầu của chúng ta. Bước hiểu yêu cầu về dữ liệu diễn ra trước bước thu thập dữ liệu và chuẩn bị dữ liệu. Đặt ra các yêu cầu cho dữ liệu rất quan trọng, nó bao gồm việc nhận dạng nội dung dữ liệu cần thiết, các định dạng, và các nguồn thu thập dữ liệu.

## Thu thập dữ liệu
Sau khi đã xác định được các yêu cầu về dữ liệu, ta cần xác định xem ta có được dữ liệu ta cần hay không. Hình dung khi ta muốn nấu một một ăn, nhưng ta không kiếm được nguyên liệu cho món ăn đó vì chúng đã qua mùa và chi phí để mua các loại nguyên liệu đó rất đắt. Trong lúc này ta cần xem xét lại các yêu cầu về dữ liệu và đưa ra các quyết định xem cần thu thập nhiều hay ít dữ liệu. Khi mà các nguyên liệu đã được thu thập, ta sẽ hiểu hơn về dữ liệu mình đang làm khi thu thập chúng. Các kĩ thuật như thống kê mô tả và mô phỏng có thể áp dụng cho tập dữ liệu để đánh giá nội dung của chúng, chất lượng của dữ liệu, và những hiểu biết có được về chúng. Thu thập dữ liệu yêu cầu sự hiểu biết về nguồn cung dữ liệu và nơi để tìm các thành phần dữ liệu khi cần thiết.

## Hiểu và chuẩn bị dữ liệu
Trong bước này ta đi trả lời câu hỏi "Dữ liệu ta thu thập được có biểu diễn cho vấn đề ta muốn giải quyết?"
Bước chuẩn bị dữ liệu giống như là bước ta loại bỏ các bụi bẩn từ thực phẩm. Đây cũng là một bước tốn nhiều thời gian trong một dự án khoa học dữ liệu. Ta cần chuyển đổi dữ liệu sang một dạng mà có thể dễ dàng thao tác và làm việc. Trong bước này ta trả lời câu hỏi "Dữ liệu cần được chuẩn bị theo cách nào?" Để làm việc hiệu quả với dữ liệu, ta cần giải quyết các giá trị bị thiếu, các quan sát trùng lặp hay xử lý các giá trị không hợp lệ. Feature enginering cũng là một phần trong quá trình chuẩn bị dữ liệu. Nó là một quá trình tạo ra các đặc tính (features) cho các hệ thống machine learning dựa trên kiến thức về chuyên ngành (domain knownledge). Một đặc tính là một mô tả cho đối tượng giúp ta giải quyết các vấn đề. Các đặc tính trong dữ liệu rất quan trọng trong các mô hình dự đoán và sẽ ảnh hưởng tới những kết quả bạn đạt được. Feature engineering còn quan trọng hơn khi ta sử dụng machine learning để phân tích dữ liệu. Khi làm việc với văn bản (text), các bước encode dữ liệu là cần thiết cho việc thao tác trên chúng. Ta cần biết được cần nhìn vào những gì trong dữ liệu để trả lời câu hỏi được đặt ra. Bước phân tích văn bản giúp đảm bảo cho các nhóm trong dữ liệu được thiết lập và các ngôn ngữ lập trình không bỏ qua các yếu tố ẩn trong dữ liệu. 

## Model dữ liệu
Hình dung đây là bước ta lấy mẫu hay nếm thử đồ ăn và xác định xem món đó đã được chưa hay cần thêm gia vị. Modeling dữ liệu là đi phát triển một model mô tả hoặc dự đoán. Một ví dụ của một mô hình mô tả đó là: nếu một người làm điều này, nghĩa là họ thích làm điều đó. Một mô hình dự đoán cho ta các kết quả là có hay không, hoặc dừng lại hay là đi tiếp. Các mô hình này dựa trên cách tiếp cận phân tích được đưa ra từ bước trước đó, hoặc là tiếp cận theo cách thống kê hay tiếp cận theo cách machine learning. 

## Đánh giá mô hình
Đánh giá mô hình thường đi đôi với xây dựng mô hình. Bước này thường được thực hiện trong khi phát triển model và trước khi triển khai model. Trong bước này ta trả lời câu hỏi "Model của chúng ta có trả lời câu hỏi ban đầu hay nó cần được tuỳ chỉnh thêm?" Đánh giá một mô hình gồm 2 bước: bước đầu tiên là bước chuẩn đoán để đảm bảo rằng này model hoạt động như mong muốn. Bước thứ hai là bước kiểm tra tính quan trọng thống kê